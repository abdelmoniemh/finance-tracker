# FinanceTracker: Technical Design

Status: Draft v0.2 · Scope: Canada and US · Audience: owner and future contributors

Companion docs: [System diagrams](diagrams.md) · [Data model with ERD and schema](data-model.md). Sections 4 and 5 below are summaries; the companion docs are the detailed reference.

## 1. Goals and non-goals

**Goals**
- One global view across CAD and USD accounts: net worth, cash flow, goal progress, upcoming payments.
- No fixed home currency. Each user picks a display currency per view; every transaction keeps its original currency and amount forever.
- Multi-user from day one, with shared spaces (owner/editor/viewer) and per-account share levels (full, balance only, hidden).
- AI-agent-first: every capability is reachable through one open API and an MCP server; the web and mobile apps are clients of the same API.
- User-defined alerts delivered through the channels the user chooses.
- Data model aligned with FDX so Canadian open banking can be added without a schema change.

**Non-goals for MVP**: investment analytics, tax features, bill pay or money movement, CSV import, email/alert parsing (both rejected), paid aggregator backups.

## 2. Architecture overview

```
 Web (Next.js)   Mobile (React Native/Expo)   Claude / ChatGPT (MCP)   3rd-party (REST + webhooks)
        \              |                              |                       /
                       v                              v
                 +---------------- API gateway (auth, rate limits) ----------------+
                 |  Public REST/JSON (OpenAPI 3.1)   |   MCP server (same service layer) |
                 +----------------------------------------------------------------+
                                      Core service layer (TypeScript)
   accounts | transactions | fx | goals | recurring | alerts | sharing | audit
                                      |
        +-----------------+-----------+------------+------------------+
        v                 v                        v                  v
   PostgreSQL        Job queue/workers        Object store        Secrets/KMS
   (system of        (sync, FX, alerts,       (exports,           (provider tokens,
   record, RLS)      recurring detection)     attachments)        envelope-encrypted)
                                      |
                       Connector layer (adapter per provider)
          Plaid (primary) | Teller (US backup) | SnapTrade (brokerage) | CA open banking (later)
```

Key principle: **one service layer, many front doors.** REST, MCP, web and mobile all call the same typed service functions, so permissions, validation and audit apply identically to humans and agents.

## 3. Stack choice

| Concern | Choice | Why |
|---|---|---|
| Language | TypeScript end to end | One type system across API, MCP, web, mobile; MCP and Plaid SDKs are first-class in TS. |
| API | Hono or Fastify on Node, OpenAPI generated from Zod schemas | Schemas drive REST validation, OpenAPI, and MCP tool definitions from one source. |
| DB | PostgreSQL 16 (managed: Neon, Supabase or RDS) | Relational integrity for money, row-level security for sharing, strong JSONB for raw provider payloads. |
| ORM/migrations | Drizzle or Kysely plus SQL migrations | Typed SQL, no hidden magic around numeric types. |
| Jobs | Postgres-backed queue (pg-boss) at MVP; Temporal or SQS later | One less moving part initially; sync jobs are idempotent so migration is easy. |
| Web | Next.js + Tailwind + a headless component kit | Mature, fast to iterate. |
| Mobile | Expo / React Native sharing the API client and Zod types | Single team can ship both; Plaid Link has an RN SDK. |
| Auth | Managed OIDC provider (WorkOS, Clerk or Auth0) with passkeys + TOTP; OAuth 2.1 for MCP and third-party apps | Do not build credential storage; MCP spec expects OAuth 2.1 with PKCE. |
| Hosting | Single cloud region in Canada (e.g. AWS ca-central-1) to start | Data residency expectations for Canadian users; US users acceptable latency. |

## 4. Data model

All money is stored as `numeric(20,6)` plus a currency code; never floats. All tables carry `id` (UUIDv7), `created_at`, `updated_at`. FDX terms are used for names where an equivalent exists (Account, Transaction, Holding, Loan, PaymentNetwork).

### 4.1 Identity and sharing
- `user` (id, email, display_currency_default, locale, tz)
- `space` (id, name, created_by). Every user gets a personal space on signup.
- `space_member` (space_id, user_id, role: owner | editor | viewer)
- `connection` (id, owner_user_id, provider, provider_item_id, status, institution_id, consent_expires_at, encrypted_access_token_ref, cursor)
- `institution` (id, name, country, providers jsonb)
- `account` (id, connection_id, owner_user_id, type, subtype, name, mask, currency, status, fdx_account_type, provider_account_id)
- `account_share` (account_id, space_id, level: full | balance_only | hidden). An account is visible in a space only through a share row; the owner's personal space is implicit full.

Visibility rules, enforced in Postgres RLS and again in the service layer:
- owner/editor in a space can see and edit what the account share level allows; viewer is read-only.
- `balance_only` exposes `account` header and `balance_snapshot` rows but no `transaction` rows.
- `hidden` removes the account from that space's queries entirely, including aggregates.

### 4.2 Money
- `balance_snapshot` (account_id, as_of, current, available, currency, source). Append-only; powers net-worth history.
- `transaction` (id, account_id, posted_at, authorized_at, amount, currency, direction, status: pending | posted, merchant_id, description_raw, category_id, provider_txn_id, pending_id, fx_original jsonb, notes, is_transfer, transfer_group_id, dedupe_key). `amount` and `currency` are the bank's values and are immutable.
- `merchant`, `category` (system tree plus user overrides), `tag`, `transaction_tag`.
- `rule` (user-defined categorization and alert-adjacent rules).
- `loan_detail` (account_id, apr, term, next_payment_due, minimum_payment, origination_amount) and `credit_detail` (statement_day, due_day, limit, statement_balance).
- `holding` and `security` tables reserved (investments phase).

### 4.3 FX
- `fx_rate` (base, quote, as_of date, rate numeric(18,10), source). Daily close from the Bank of Canada Valet API (free, authoritative for CAD) with ECB/other as cross-check; intraday rates only for display "live" mode.
- Transactions are never rewritten. Conversion happens at read time with an explicit **rate policy**:
  - `transaction_date` (default for cash flow and budgets): rate on the posting date.
  - `period_end` (default for net worth and balances): rate at the snapshot date.
  - `latest`: today's rate, for "what is this worth now".
- Cards that bill in a foreign currency: if the provider supplies the original foreign amount, store it in `fx_original` and also keep the billed amount; show both. The actually-billed amount is the source of truth for the bank-side total.
- Totals always return `{amount, currency, rate_policy, rates_used[]}` so the UI and agents can explain where a number came from. This explainability is a core differentiator over tools that silently convert.

### 4.4 Goals, recurring, alerts
- `goal` (id, space_id, name, kind: savings | debt_payoff | net_worth | spending_cap, target_amount, target_currency, target_date, funding_links). Goals are denominated in one currency but are funded by any mix of accounts; progress is computed by converting linked balances or contributions into the goal currency. This is what "goals sit above currencies" means in practice.
- `goal_account_link` (goal_id, account_id, allocation: percent | fixed | all).
- `recurring_series` (id, space_id, merchant_id, expected_amount, currency, cadence, next_expected_date, confidence, source: detected | user, status). Detection runs in a job over 12+ months of history (merchant + amount tolerance + interval clustering) and uses provider recurring endpoints as a hint.
- `upcoming_payment` is a view over `recurring_series`, `credit_detail` (statement and due dates), and `loan_detail`, with dates, amounts and currencies, so "what is due in the next 14 days across both currencies" is one query.
- `alert_rule` (id, owner_user_id, space_id, definition jsonb, channels[], cooldown, enabled) and `alert_event` (rule_id, fired_at, payload, delivered_via).

### 4.5 Provenance and audit
- `raw_payload` (connection_id, received_at, kind, body jsonb, encrypted at rest) kept 90 days for debugging and re-normalization.
- `audit_log` (actor_type: user | agent | system, actor_id, on_behalf_of, action, resource, before/after hash, client_id). Every write by an AI agent is attributed to the agent client and the user it acts for.

## 5. Connector and sync architecture

**Connector interface** (one adapter per provider; the rest of the system never imports a provider SDK):
```
link(userId) -> LinkSession            // start provider-hosted link flow
exchange(publicToken) -> Connection
listAccounts(conn) -> FdxAccount[]
syncTransactions(conn, cursor) -> {added, modified, removed, nextCursor}
getBalances(conn) -> BalanceSnapshot[]
getLiabilities(conn) -> LoanDetail/CreditDetail[]
handleWebhook(req) -> SyncHint[]
revoke(conn)
```
Adapters normalize into FDX-aligned DTOs before anything touches the DB.

**Providers**
- **Plaid** is the primary: supports RBC, CIBC and Chase, and covers Canada and the US. Use `/transactions/sync` (cursor-based), `/accounts/balance/get` on demand, Liabilities for credit/loan details, and Recurring Transactions as a detection hint.
- **Teller** (US) and **SnapTrade** (brokerages) as free backups, activated per institution when Plaid is degraded or lacks coverage. A `connection` can be flagged `fallback_for` another so the user sees one account, not two. Account matching across providers uses institution + mask + type + currency, confirmed by the user the first time.
- **Canadian open banking** adapter later (FDX-based consumer-driven banking), built as its own sub-project; the FDX-aligned model means it is an adapter, not a migration.

**Sync flow**
1. Webhook (or scheduled poll, every few hours as a safety net) enqueues `sync_connection(conn_id)`.
2. Worker takes a per-connection advisory lock, calls `syncTransactions` with the stored cursor, and writes `added/modified/removed` in one DB transaction together with the new cursor. Cursor advance and data write are atomic; crash means replay, and `dedupe_key = provider + provider_txn_id` makes replay harmless.
3. Pending to posted: link by `pending_id`, update in place; never double-count.
4. Post-process jobs: categorize, detect transfers (same amount, opposite sign, within 3 days, different accounts, possibly different currencies via FX tolerance), recompute recurring, evaluate alerts, refresh goal progress.
5. Health: `connection.status` (healthy | login_required | degraded | revoked), surfaced in UI and as an alert. Re-auth is a one-tap Plaid update-mode link.

**Transfer detection across currencies** matters here: a CAD to USD transfer shows as two different amounts. Match using the FX rate band for the date (rate ± 1.5%) plus the user's known account pairs, then mark both legs `is_transfer` so they do not appear as income or spend.

## 6. Auth, sharing and security

**Authentication**: OIDC login with passkeys; step-up auth for sensitive actions (linking a bank, creating API keys, sharing an account).

**Authorization**: three layers.
1. Space role (owner/editor/viewer).
2. Per-account share level (full / balance only / hidden).
3. Client scope. API keys and OAuth clients carry scopes such as `read:balances`, `read:transactions`, `write:goals`, `write:alerts`. Money movement does not exist, so there is no scope for it. Agent connections default to read-only plus an explicit opt-in for writes.
Postgres RLS enforces 1 and 2 using `SET LOCAL app.user_id` per request, so a bug in application code cannot leak a hidden account.

**Data protection**
- Provider access tokens are never in the main DB in plaintext: envelope encryption with a per-tenant data key wrapped by cloud KMS; tokens decrypted only inside connector workers.
- Bank credentials are never seen or stored (provider-hosted link flows only).
- TLS everywhere; AES-256 at rest; field-level encryption for `description_raw`/notes is optional later.
- PII minimization: no SIN/SSN, no full account numbers (mask only).
- Secrets via the cloud secret manager; no secrets in repo; dependency and secret scanning in CI.
- Logging scrubs amounts, merchants and tokens by default; audit log is append-only.

**Compliance posture**: Canada (PIPEDA, Quebec Law 25 consent and deletion rights) and US (GLBA-adjacent practices, state privacy laws). Plaid production access requires a security questionnaire; plan for it. Provide full export and full delete (including provider revoke) from day one. Pursue SOC 2 Type I before opening to the public.

## 7. API and MCP surface

**REST (OpenAPI 3.1)**, versioned at `/v1`, cursor pagination, idempotency keys on writes, webhooks with HMAC signatures.

Core resources: `/accounts`, `/transactions`, `/balances/history`, `/net-worth`, `/cashflow`, `/goals`, `/upcoming-payments`, `/recurring`, `/alerts`, `/spaces`, `/connections`, `/fx/rates`, `/exports`.

Every aggregate endpoint accepts `display_currency` and `rate_policy` and returns the rates used.

**MCP server** (remote, streamable HTTP, OAuth 2.1 + PKCE; the same tool definitions are generated from the REST schemas):

| Tool | Purpose |
|---|---|
| `get_financial_snapshot` | Net worth, cash, debt, 30-day cash flow, in a chosen display currency, with per-currency breakdown |
| `list_accounts`, `get_account` | Accounts with balances and connection health |
| `search_transactions` | Filters: date, amount, merchant, category, account, currency, text; returns original and converted amounts |
| `get_spending_summary` | Group by category/merchant/month in any display currency |
| `get_upcoming_payments` | Next N days across currencies |
| `get_goal_progress`, `create_goal`, `update_goal` | Goals and projections |
| `explain_conversion` | Show the rates and policy behind any number |
| `create_alert_rule`, `list_alert_rules` | Natural-language-friendly alert definitions |
| `categorize_transaction`, `create_rule` | Edits, attributed to the agent in the audit log |
| `share_account` (write, step-up required) | Change share level |

Design rules for agent-friendliness: tool results are compact, typed JSON with stable field names and ISO currency codes; every number carries its currency; errors say what to do next; destructive or sharing operations require explicit confirmation parameters; resources expose `finance://snapshot` and `finance://goals` for passive context. Prompt-injection stance: transaction descriptions and notes are untrusted text, returned to agents in a clearly delimited field and never executed as instructions; write tools are scope-gated so injected text cannot silently change data.

## 8. Alerts

`alert_rule.definition` is a small typed DSL (also expressible in natural language, then parsed and confirmed by the user):
- **Trigger types**: transaction match (amount, merchant, category, currency), balance threshold (per account or aggregate in display currency), upcoming payment due in N days, goal off-track, spending over budget, connection needs re-auth, large FX-impacted change, new recurring charge detected, price change on a subscription.
- **Evaluation**: event-driven after each sync for transaction and balance triggers; scheduled for date-based ones.
- **Channels**: push, email, SMS (optional), webhook, and MCP resource/notification. Cooldowns and quiet hours per rule. Alerts respect sharing: a viewer is never notified about data they cannot see.

## 9. Observability and quality
- Structured logs (scrubbed), OpenTelemetry traces across API and workers, per-connection sync metrics, alerting on sync failure rate by provider.
- Testing: unit tests for money math (property tests for FX conversion and rounding), contract tests per connector against recorded fixtures plus sandbox, RLS tests that attempt cross-user reads, end-to-end tests for the link-to-dashboard flow.
- Money rules: banker's rounding only at presentation; sums are computed in the highest precision then rounded once.

## 10. MVP plan

**Phase 0: foundation (week 1-2).** Monorepo (pnpm + Turborepo), CI, Postgres schema + migrations, auth, RLS skeleton, OpenAPI generation.

**Phase 1: connect and see (week 3-5).** Plaid Link (web), connection, account and transaction sync, balance snapshots, FX table loader (Bank of Canada), net-worth and account list views with display currency switch and "show original currency" toggle.

**Phase 2: understand (week 6-8).** Categories and rules, transfer detection including cross-currency, cash-flow view, recurring detection, upcoming payments view.

**Phase 3: goals and agents (week 9-11).** Goals with multi-currency funding, MCP server v1 (read tools), API keys and OAuth for agents, audit log.

**Phase 4: share and alert (week 12-14).** Spaces with roles and account share levels, alert rules and channels, mobile app (Expo) with push.

**Phase 5: hardening and beta.** Teller and SnapTrade adapters, security review, export/delete, Plaid production approval, invite-only beta with the owner's RBC, CIBC and Chase accounts as the first real-world test.

**Later**: investments, tax, Canadian open banking connector, ChatGPT app surface.

## 11. Key risks and open questions
- **Plaid coverage and quality in Canada** for RBC and CIBC (data freshness, pending handling). Mitigation: connector abstraction, health metrics, and the open banking sub-project.
- **Plaid production cost and approval** for a multi-user product; need pricing check before public launch.
- **FX semantics on foreign-currency card spend**: depends on what each provider exposes; fallback is to infer the rate from billed vs. original amount.
- **Regulatory**: becoming a data recipient under Canada's consumer-driven banking framework will require accreditation; scope later.
- **Agent safety**: prompt injection through merchant names and notes; mitigated by scopes, confirmations and delimiting, but needs an explicit threat model before the MCP server opens to third parties.
- **Open questions for the owner**: preferred cloud/vendor, budget ceiling for per-connection fees, whether the product is hosted for others or self-hostable first, and whether Quebec French localization is needed at launch.
