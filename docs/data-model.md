# Data Model

PostgreSQL 16. Conventions:
- Primary keys are UUIDv7 (`uuid`), generated in the application.
- Every table has `created_at timestamptz not null default now()` and (where mutable) `updated_at`.
- Money: `numeric(20,6)` plus an ISO 4217 `char(3)` currency. No floats anywhere.
- Enumerations are Postgres enums or `text` with check constraints (listed per table).
- Tables that hold user data have RLS enabled; policies are described in section 4.
- Names follow FDX terms where an equivalent exists (Account, Transaction, Holding, Loan).

## 1. Entity relationship diagram

```mermaid
erDiagram
  USER ||--o{ SPACE_MEMBER : "belongs via"
  SPACE ||--o{ SPACE_MEMBER : has
  USER ||--o{ CONNECTION : owns
  INSTITUTION ||--o{ CONNECTION : "at"
  CONNECTION ||--o{ ACCOUNT : provides
  ACCOUNT ||--o{ ACCOUNT_SHARE : "shared via"
  SPACE ||--o{ ACCOUNT_SHARE : receives
  ACCOUNT ||--o{ BALANCE_SNAPSHOT : has
  ACCOUNT ||--o{ TRANSACTION : has
  ACCOUNT ||--o| LOAN_DETAIL : "may have"
  ACCOUNT ||--o| CREDIT_DETAIL : "may have"
  MERCHANT ||--o{ TRANSACTION : "appears in"
  CATEGORY ||--o{ TRANSACTION : classifies
  CATEGORY ||--o{ CATEGORY : "parent of"
  TRANSACTION }o--o{ TAG : "tagged via TRANSACTION_TAG"
  TRANSFER_GROUP ||--o{ TRANSACTION : links
  SPACE ||--o{ RULE : defines
  SPACE ||--o{ GOAL : tracks
  GOAL ||--o{ GOAL_ACCOUNT_LINK : "funded by"
  ACCOUNT ||--o{ GOAL_ACCOUNT_LINK : funds
  SPACE ||--o{ RECURRING_SERIES : detects
  MERCHANT ||--o{ RECURRING_SERIES : "for"
  USER ||--o{ ALERT_RULE : creates
  ALERT_RULE ||--o{ ALERT_EVENT : fires
  USER ||--o{ API_CLIENT : registers
  API_CLIENT ||--o{ AUDIT_LOG : "acts in"
  FX_RATE }o--|| CURRENCY : "base/quote"
  CONNECTION ||--o{ RAW_PAYLOAD : retains

  USER {
    uuid id PK
    text email UK
    char3 default_display_currency
    text locale
    text timezone
  }
  SPACE {
    uuid id PK
    text name
    uuid created_by FK
    bool is_personal
  }
  SPACE_MEMBER {
    uuid space_id PK
    uuid user_id PK
    text role
  }
  CONNECTION {
    uuid id PK
    uuid owner_user_id FK
    text provider
    text status
    bytea token_ciphertext
    text sync_cursor
  }
  ACCOUNT {
    uuid id PK
    uuid connection_id FK
    uuid owner_user_id FK
    text type
    char3 currency
    text mask
  }
  ACCOUNT_SHARE {
    uuid account_id PK
    uuid space_id PK
    text level
  }
  TRANSACTION {
    uuid id PK
    uuid account_id FK
    date posted_on
    numeric amount
    char3 currency
    text status
    text dedupe_key UK
  }
  BALANCE_SNAPSHOT {
    uuid id PK
    uuid account_id FK
    date as_of
    numeric current_balance
    numeric available_balance
  }
  GOAL {
    uuid id PK
    uuid space_id FK
    text kind
    numeric target_amount
    char3 target_currency
    date target_date
  }
  FX_RATE {
    char3 base PK
    char3 quote PK
    date as_of PK
    numeric rate
    text source
  }
  RECURRING_SERIES {
    uuid id PK
    uuid space_id FK
    numeric expected_amount
    char3 currency
    text cadence
    date next_expected
  }
  ALERT_RULE {
    uuid id PK
    uuid owner_user_id FK
    jsonb definition
    text_array channels
  }
```

## 2. Table-level schema

The DDL below is the intended shape; the migration files in the repository will be the source of truth once they exist.

### 2.1 Reference data

```sql
create table currency (
  code        char(3) primary key,          -- ISO 4217
  minor_unit  smallint not null,            -- digits for display (CAD 2, JPY 0)
  name        text not null
);

create table institution (
  id           uuid primary key,
  name         text not null,
  country      char(2) not null check (country in ('CA','US')),
  fdx_id       text,                         -- FDX provider id when known
  provider_ids jsonb not null default '{}',  -- {"plaid":"ins_...","teller":"..."}
  logo_url     text,
  created_at   timestamptz not null default now()
);

create table fx_rate (
  base     char(3) not null references currency(code),
  quote    char(3) not null references currency(code),
  as_of    date    not null,
  rate     numeric(18,10) not null check (rate > 0),  -- 1 base = rate quote
  source   text not null,                              -- 'boc_valet', 'ecb', ...
  is_carried_forward boolean not null default false,   -- weekend / holiday fill
  primary key (base, quote, as_of)
);
```
Inverse rates are derived (`1/rate`) rather than stored, and cross rates go through CAD (Bank of Canada publishes CAD pairs).

### 2.2 Identity and sharing

```sql
create table app_user (
  id                       uuid primary key,
  auth_subject             text not null unique,  -- OIDC sub
  email                    text not null unique,
  display_name             text,
  default_display_currency char(3) not null references currency(code) default 'CAD',
  locale                   text not null default 'en-CA',
  timezone                 text not null default 'America/Toronto',
  created_at               timestamptz not null default now(),
  deleted_at               timestamptz
);

create table space (
  id          uuid primary key,
  name        text not null,
  is_personal boolean not null default false,
  created_by  uuid not null references app_user(id),
  created_at  timestamptz not null default now()
);
-- exactly one personal space per user
create unique index one_personal_space on space (created_by) where is_personal;

create table space_member (
  space_id   uuid not null references space(id) on delete cascade,
  user_id    uuid not null references app_user(id) on delete cascade,
  role       text not null check (role in ('owner','editor','viewer')),
  invited_by uuid references app_user(id),
  created_at timestamptz not null default now(),
  primary key (space_id, user_id)
);

create table api_client (
  id            uuid primary key,
  owner_user_id uuid not null references app_user(id) on delete cascade,
  kind          text not null check (kind in ('api_key','oauth_app','mcp_agent')),
  name          text not null,
  scopes        text[] not null,              -- 'read:balances', 'write:goals', ...
  key_hash      bytea,                         -- for api_key; never store the key
  last_used_at  timestamptz,
  revoked_at    timestamptz,
  created_at    timestamptz not null default now()
);
```

### 2.3 Connections and accounts

```sql
create table connection (
  id                 uuid primary key,
  owner_user_id      uuid not null references app_user(id) on delete cascade,
  institution_id     uuid not null references institution(id),
  provider           text not null check (provider in ('plaid','teller','snaptrade','ca_open_banking')),
  provider_item_id   text not null,
  status             text not null check (status in ('healthy','degraded','login_required','revoked','pending')),
  fallback_for       uuid references connection(id),   -- backup connection for another
  token_ciphertext   bytea not null,                   -- envelope-encrypted
  token_key_id       text not null,                    -- KMS key / version
  sync_cursor        text,
  last_synced_at     timestamptz,
  last_error         jsonb,
  consent_expires_at timestamptz,
  created_at         timestamptz not null default now(),
  unique (provider, provider_item_id)
);

create table account (
  id                  uuid primary key,
  connection_id       uuid not null references connection(id) on delete cascade,
  owner_user_id       uuid not null references app_user(id) on delete cascade,
  provider_account_id text not null,
  name                text not null,
  official_name       text,
  mask                text,                              -- last 2-4 digits only
  type                text not null check (type in
                       ('depository','credit','loan','investment','other')),
  subtype             text,                              -- chequing, savings, tfsa, rrsp, mortgage, ...
  fdx_account_type    text,
  currency            char(3) not null references currency(code),
  is_asset            boolean generated always as (type in ('depository','investment')) stored,
  status              text not null default 'active' check (status in ('active','closed','hidden_by_owner')),
  created_at          timestamptz not null default now(),
  updated_at          timestamptz not null default now(),
  unique (connection_id, provider_account_id)
);

create table account_share (
  account_id uuid not null references account(id) on delete cascade,
  space_id   uuid not null references space(id) on delete cascade,
  level      text not null check (level in ('full','balance_only','hidden')),
  created_at timestamptz not null default now(),
  primary key (account_id, space_id)
);
-- An account's owner always sees it in their personal space (enforced in the view layer).

create table balance_snapshot (
  id                uuid primary key,
  account_id        uuid not null references account(id) on delete cascade,
  as_of             date not null,
  current_balance   numeric(20,6) not null,
  available_balance numeric(20,6),
  currency          char(3) not null references currency(code),
  source            text not null check (source in ('provider','derived','manual')),
  created_at        timestamptz not null default now(),
  unique (account_id, as_of, source)
);
create index on balance_snapshot (account_id, as_of desc);

create table loan_detail (
  account_id          uuid primary key references account(id) on delete cascade,
  apr                 numeric(7,4),
  term_months         int,
  origination_amount  numeric(20,6),
  next_payment_due    date,
  minimum_payment     numeric(20,6),
  maturity_date       date
);

create table credit_detail (
  account_id        uuid primary key references account(id) on delete cascade,
  credit_limit      numeric(20,6),
  statement_day     smallint check (statement_day between 1 and 31),
  due_day           smallint check (due_day between 1 and 31),
  last_statement_balance numeric(20,6),
  minimum_payment   numeric(20,6),
  apr               numeric(7,4)
);
```

### 2.4 Transactions

```sql
create table merchant (
  id          uuid primary key,
  name        text not null,
  normalized  text not null unique,         -- canonical key
  website     text,
  created_at  timestamptz not null default now()
);

create table category (
  id         uuid primary key,
  owner_user_id uuid references app_user(id),   -- null = system category
  parent_id  uuid references category(id),
  name       text not null,
  kind       text not null check (kind in ('income','expense','transfer')),
  created_at timestamptz not null default now()
);

create table transfer_group (
  id         uuid primary key,
  matched_by text not null check (matched_by in ('auto','user')),
  confidence numeric(4,3),
  created_at timestamptz not null default now()
);

create table transaction (
  id                  uuid primary key,
  account_id          uuid not null references account(id) on delete cascade,
  provider_txn_id     text not null,
  dedupe_key          text not null unique,          -- provider || ':' || provider_txn_id
  status              text not null check (status in ('pending','posted')),
  pending_of          uuid references transaction(id),
  authorized_on       date,
  posted_on           date not null,
  amount              numeric(20,6) not null,        -- signed: negative = money out
  currency            char(3) not null references currency(code),   -- IMMUTABLE bank currency
  original_amount     numeric(20,6),                 -- foreign-currency spend, if provided
  original_currency   char(3) references currency(code),
  implied_fx_rate     numeric(18,10),                -- derived from amount / original_amount
  description_raw     text not null,
  merchant_id         uuid references merchant(id),
  category_id         uuid references category(id),
  category_source     text check (category_source in ('provider','rule','model','user')),
  transfer_group_id   uuid references transfer_group(id),
  is_transfer         boolean not null default false,
  notes               text,
  excluded_from_reports boolean not null default false,
  created_at          timestamptz not null default now(),
  updated_at          timestamptz not null default now()
);
create index on transaction (account_id, posted_on desc);
create index on transaction (merchant_id);
create index on transaction (category_id);
create index on transaction (transfer_group_id) where transfer_group_id is not null;
create index txn_search on transaction using gin (to_tsvector('simple', description_raw));

create table tag (
  id uuid primary key, space_id uuid not null references space(id) on delete cascade,
  name text not null, unique (space_id, name)
);
create table transaction_tag (
  transaction_id uuid references transaction(id) on delete cascade,
  tag_id uuid references tag(id) on delete cascade,
  primary key (transaction_id, tag_id)
);

create table rule (
  id         uuid primary key,
  space_id   uuid not null references space(id) on delete cascade,
  priority   int not null,
  match      jsonb not null,     -- {merchant_contains, amount_range, account_id, currency}
  actions    jsonb not null,     -- {set_category, add_tag, exclude}
  enabled    boolean not null default true,
  created_by uuid not null references app_user(id),
  created_at timestamptz not null default now()
);
```
Amounts on `transaction` and `balance_snapshot` are append/immutable from the user's point of view. Edits touch category, merchant, notes and tags only.

### 2.5 Goals

```sql
create table goal (
  id              uuid primary key,
  space_id        uuid not null references space(id) on delete cascade,
  name            text not null,
  kind            text not null check (kind in ('savings','debt_payoff','net_worth','spending_cap')),
  target_amount   numeric(20,6) not null,
  target_currency char(3) not null references currency(code),
  target_date     date,
  starting_amount numeric(20,6) not null default 0,   -- in target currency at creation
  status          text not null default 'active' check (status in ('active','achieved','paused','archived')),
  created_by      uuid not null references app_user(id),
  created_at      timestamptz not null default now()
);

create table goal_account_link (
  goal_id    uuid references goal(id) on delete cascade,
  account_id uuid references account(id) on delete cascade,
  allocation_type text not null check (allocation_type in ('all','percent','fixed')),
  allocation_value numeric(20,6),          -- percent (0-100) or fixed amount in account currency
  primary key (goal_id, account_id)
);
```
Progress is computed at read time: for each linked account, take its balance (or contributions), apply the allocation, convert into `target_currency` with the chosen rate policy (default `latest`), and sum. Caching lives in a derived table `goal_progress_cache` that is rebuildable and not a source of truth.

### 2.6 Recurring and upcoming payments

```sql
create table recurring_series (
  id               uuid primary key,
  space_id         uuid not null references space(id) on delete cascade,
  account_id       uuid references account(id),
  merchant_id      uuid references merchant(id),
  label            text not null,
  expected_amount  numeric(20,6) not null,
  amount_tolerance numeric(5,4) not null default 0.05,
  currency         char(3) not null references currency(code),
  cadence          text not null check (cadence in ('weekly','biweekly','semimonthly','monthly','quarterly','annual')),
  next_expected    date,
  confidence       numeric(4,3),
  source           text not null check (source in ('detected','provider','user')),
  status           text not null default 'active' check (status in ('active','paused','ended','dismissed'))
);

-- derived view
create view upcoming_payment as
  select 'recurring' as kind, rs.id as ref_id, rs.space_id, rs.label, rs.next_expected as due_on,
         rs.expected_amount as amount, rs.currency
    from recurring_series rs where rs.status = 'active'
  union all
  select 'credit_card', cd.account_id, null, 'Card payment', /* computed from due_day */ null, cd.minimum_payment, a.currency
    from credit_detail cd join account a on a.id = cd.account_id
  union all
  select 'loan', ld.account_id, null, 'Loan payment', ld.next_payment_due, ld.minimum_payment, a.currency
    from loan_detail ld join account a on a.id = ld.account_id;
```
The view is simplified here; the real one resolves due dates and applies share-level filtering.

### 2.7 Alerts

```sql
create table alert_rule (
  id            uuid primary key,
  owner_user_id uuid not null references app_user(id) on delete cascade,
  space_id      uuid not null references space(id) on delete cascade,
  name          text not null,
  definition    jsonb not null,           -- typed DSL, validated by Zod
  channels      text[] not null,          -- push, email, sms, webhook, mcp
  cooldown      interval not null default '1 hour',
  quiet_hours   jsonb,
  enabled       boolean not null default true,
  created_via   text not null check (created_via in ('ui','api','agent')),
  created_at    timestamptz not null default now()
);

create table alert_event (
  id            uuid primary key,
  alert_rule_id uuid not null references alert_rule(id) on delete cascade,
  fired_at      timestamptz not null default now(),
  payload       jsonb not null,
  delivered_via text[] not null default '{}',
  status        text not null check (status in ('queued','sent','failed','suppressed'))
);
```

Example `definition` values:
```json
{"type":"transaction_match","amount_gte":{"value":500,"currency":"CAD"},"direction":"out"}
{"type":"balance_below","scope":"all_depository","threshold":{"value":2000,"currency":"CAD"}}
{"type":"payment_due","within_days":3}
{"type":"goal_off_track","goal_id":"..."}
{"type":"connection_needs_attention"}
```

### 2.8 Operations and provenance

```sql
create table raw_payload (
  id            uuid primary key,
  connection_id uuid not null references connection(id) on delete cascade,
  kind          text not null,
  received_at   timestamptz not null default now(),
  body_ciphertext bytea not null,
  expires_at    timestamptz not null default now() + interval '90 days'
);

create table audit_log (
  id            uuid primary key,
  occurred_at   timestamptz not null default now(),
  actor_type    text not null check (actor_type in ('user','agent','system')),
  actor_user_id uuid references app_user(id),
  api_client_id uuid references api_client(id),
  on_behalf_of  uuid references app_user(id),
  action        text not null,
  resource_type text not null,
  resource_id   uuid,
  space_id      uuid,
  diff_hash     bytea,
  request_id    text
);
-- append-only: revoke UPDATE/DELETE from the application role.
```

## 3. Derived queries (examples)

Net worth at a date in a display currency:
```sql
select sum(bs.current_balance * (case when a.is_asset then 1 else -1 end)
           * coalesce(fx.rate, 1)) as net_worth
from account a
join lateral (
  select * from balance_snapshot b
  where b.account_id = a.id and b.as_of <= :as_of order by b.as_of desc limit 1
) bs on true
left join lateral fx_lookup(a.currency, :display_currency, :as_of) fx on true
where a.id in (select account_id from visible_accounts(:user, :space, 'balance'));
```
`fx_lookup` returns the most recent rate on or before the date, going through CAD when no direct pair exists. `visible_accounts(user, space, need)` applies role and share level and is the single choke point used by every read path.

## 4. Row-level security

Each request opens a transaction and runs `select set_config('app.user_id', :uid, true)`.

- `account`: visible if `owner_user_id = app.user_id` or an `account_share` row links it to a space where the user is a member and `level <> 'hidden'`.
- `transaction`, `loan_detail`, `credit_detail`: same, but only when the level is `full` (or the user owns the account).
- `balance_snapshot`: level `full` or `balance_only`.
- `goal`, `rule`, `tag`, `recurring_series`, `alert_rule`: visible to members of the space; writes need `editor` or `owner`. Alert evaluation filters recipients by the same visibility.
- `connection`, `raw_payload`: owner only; token columns are never selectable by the API role (only the worker role through a security-definer function).
- `audit_log`: insert-only for the app role; read limited to the actor and space owners.

Aggregates over a space (net worth, cash flow) are computed from the same visibility function, so a `hidden` account never contributes to a total.

## 5. Open modeling questions
- Whether `transaction.amount` stays signed or moves to unsigned amount plus direction for FDX parity (currently signed; adapters convert).
- Whether to model investments (`holding`, `security`, `lot`) before the investments phase or keep the tables reserved only.
- Storing a per-user history of the preferred display currency, versus only the latest.
- Handling accounts that hold multiple currencies in one account (some brokerages): likely one `account` row per currency sub-balance, grouped under a parent.
