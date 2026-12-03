# System Diagrams

All diagrams are Mermaid and render on GitHub. See [technical-design.md](technical-design.md) for rationale and [data-model.md](data-model.md) for schema.

## 1. System architecture

```mermaid
flowchart TB
  subgraph Clients
    WEB[Web app<br/>Next.js]
    MOB[Mobile app<br/>Expo / React Native]
    AGENT[AI agents<br/>Claude, ChatGPT via MCP]
    EXT[Third-party apps<br/>REST + webhooks]
  end

  subgraph Edge
    GW[API gateway<br/>TLS, rate limits, OAuth 2.1 / API keys]
  end

  subgraph Core["Core service (TypeScript)"]
    REST[REST /v1<br/>OpenAPI 3.1]
    MCP[MCP server<br/>streamable HTTP]
    SVC[Service layer<br/>accounts, transactions, fx, goals,<br/>recurring, alerts, sharing, audit]
    AUTHZ[Authorization<br/>role + share level + scope]
  end

  subgraph Workers
    Q[(Job queue<br/>pg-boss)]
    SYNC[Sync workers]
    POST[Post-processing<br/>categorize, transfers, recurring]
    FXJ[FX rate loader]
    ALERT[Alert evaluator + dispatcher]
  end

  subgraph Connectors
    PLAID[Plaid<br/>primary]
    TELLER[Teller<br/>US backup]
    SNAP[SnapTrade<br/>brokerages]
    CAOB[Canadian open banking<br/>later, FDX]
  end

  subgraph Data
    PG[(PostgreSQL<br/>RLS enabled)]
    OBJ[(Object store<br/>exports)]
    KMS[Secrets / KMS<br/>envelope encryption]
  end

  subgraph Notify
    PUSH[Push]
    MAIL[Email]
    HOOK[Webhooks]
  end

  WEB & MOB & EXT --> GW
  AGENT --> GW
  GW --> REST
  GW --> MCP
  REST --> AUTHZ
  MCP --> AUTHZ
  AUTHZ --> SVC
  SVC --> PG
  SVC --> Q
  Q --> SYNC & POST & FXJ & ALERT
  SYNC --> PLAID & TELLER & SNAP & CAOB
  SYNC --> PG
  SYNC -. decrypt tokens .-> KMS
  POST --> PG
  FXJ --> PG
  ALERT --> PG
  ALERT --> PUSH & MAIL & HOOK
  PLAID & TELLER & SNAP -- webhooks --> GW
  SVC --> OBJ
```

## 2. Account linking and sync flow

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant C as Client (web/mobile)
  participant API as API
  participant P as Provider (Plaid)
  participant W as Sync worker
  participant DB as PostgreSQL
  participant K as KMS

  U->>C: Add account
  C->>API: POST /connections/link-session
  API->>P: create link token
  P-->>API: link_token
  API-->>C: link_token
  C->>P: Provider-hosted Link (bank login, consent)
  P-->>C: public_token
  C->>API: POST /connections/exchange
  API->>P: exchange public_token
  P-->>API: access_token, item_id
  API->>K: wrap access_token
  API->>DB: insert connection, accounts
  API->>W: enqueue initial sync

  loop on webhook or scheduled poll
    P-->>API: webhook (transactions updated)
    API->>W: enqueue sync_connection
    W->>DB: advisory lock on connection
    W->>K: unwrap token
    W->>P: transactions/sync(cursor)
    P-->>W: added, modified, removed, next_cursor
    W->>DB: BEGIN, upsert by dedupe_key, apply removals, save cursor, COMMIT
    W->>W: enqueue post-processing
  end
```

## 3. Post-processing pipeline

```mermaid
flowchart LR
  A[Raw sync batch] --> B[Normalize to FDX-aligned DTO]
  B --> C[Upsert transactions<br/>dedupe_key]
  C --> D[Link pending to posted]
  D --> E[Merchant + category<br/>rules, then model]
  E --> F[Transfer detection<br/>cross-currency aware]
  F --> G[Recurring detection]
  G --> H[Balance snapshot]
  H --> I[Goal progress refresh]
  I --> J[Evaluate alert rules]
  J --> K{Fired?}
  K -- yes --> L[Dispatch to channels<br/>filtered by sharing]
  K -- no --> M[Done]
```

## 4. Multi-currency read path (FX)

```mermaid
flowchart TB
  REQ[Request: net worth, cash flow, goal progress<br/>display_currency=USD, rate_policy=period_end] --> AUTH[Authorize: spaces + share levels]
  AUTH --> Q[Query base rows in original currency<br/>GROUP BY currency, date bucket]
  Q --> POL{rate_policy}
  POL -- transaction_date --> R1[Rate on each posting date]
  POL -- period_end --> R2[Rate at snapshot / period end]
  POL -- latest --> R3[Today's rate]
  R1 & R2 & R3 --> FX[(fx_rate<br/>Bank of Canada daily,<br/>weekend carry-forward)]
  FX --> CONV[Convert per currency bucket<br/>full precision, round once]
  CONV --> OUT["Response:<br/>total, display_currency, per-currency breakdown,<br/>rate_policy, rates_used[]"]
```

Rules: stored amounts are never modified; conversion happens only at read time; every aggregate returns the rates it used so users and agents can see how the number was produced.

## 5. Authorization and sharing

```mermaid
flowchart TB
  REQ[Request with token] --> ID[Resolve user + client + scopes]
  ID --> SC{Client scope allows<br/>this operation?}
  SC -- no --> D1[403]
  SC -- yes --> SP[Resolve spaces for user<br/>space_member role]
  SP --> RL{Role allows action?<br/>viewer = read only}
  RL -- no --> D2[403]
  RL -- yes --> AS[Join account_share for space]
  AS --> LV{Share level}
  LV -- full --> F[Account + balances + transactions]
  LV -- balance_only --> B[Account header + balances only]
  LV -- hidden --> H[Excluded from rows AND aggregates]
  F & B --> RLS[Postgres RLS re-checks<br/>SET LOCAL app.user_id]
  RLS --> OK[Result + audit_log entry]
```

```mermaid
flowchart LR
  subgraph Personal["Alex's personal space"]
    A1[Chase checking<br/>USD]
    A2[RBC chequing<br/>CAD]
    A3[CIBC card<br/>CAD]
  end
  subgraph Shared["Household space"]
    M1[Alex: owner]
    M2[Sam: editor]
    M3[Parent: viewer]
  end
  A1 -- full --> Shared
  A2 -- balance_only --> Shared
  A3 -. hidden .-> Shared
```

## 6. Connector failover

```mermaid
stateDiagram-v2
  [*] --> Healthy
  Healthy --> Degraded: error rate or staleness over threshold
  Degraded --> Healthy: recovered
  Degraded --> FallbackActive: backup provider available
  FallbackActive --> Healthy: primary recovered, user confirms account match
  Healthy --> LoginRequired: provider signals re-auth
  LoginRequired --> Healthy: update-mode link completed
  Healthy --> Revoked: user or provider revokes
  Revoked --> [*]
```

## 7. Agent (MCP) interaction

```mermaid
sequenceDiagram
  actor U as User
  participant A as AI agent
  participant M as MCP server
  participant S as Service layer
  participant DB as PostgreSQL

  U->>A: "What bills are due this week, in CAD?"
  A->>M: get_upcoming_payments(days=7, display_currency=CAD)
  M->>M: validate OAuth token, scope read:payments
  M->>S: upcomingPayments(user, filters)
  S->>DB: query (RLS applied)
  DB-->>S: rows with original currency
  S-->>M: items + converted totals + rates_used
  M-->>A: compact JSON
  A-->>U: Answer with amounts in CAD and originals
  Note over A,M: Writes (create_goal, share_account) require write scope, sharing needs step-up confirmation. All writes audited with agent client id.
```
