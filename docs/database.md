# Database Schema

Predict Market uses PostgreSQL 16 with 17 embedded SQL migrations (`migrations/0001_init_ledger.sql` through `migrations/0017_basket.sql`) applied automatically at startup under a session advisory lock (`internal/db/migrate.go`).

## Entity-Relationship Diagram

```mermaid
erDiagram
    users {
        bigint id PK
        text username
        text first_name
        text ton_deposit_memo UK
        timestamptz created_at
        timestamptz last_seen
    }

    accounts {
        bigserial id PK
        text type
        bigint owner_user_id
        text currency
        boolean allow_negative
        bigint balance_nano
        timestamptz created_at
    }

    ledger_transactions {
        bigserial id PK
        text kind
        text reference
        text idempotency_key UK
        jsonb metadata
        timestamptz created_at
    }

    ledger_entries {
        bigserial id PK
        bigint tx_id FK
        bigint account_id FK
        bigint amount_nano
        timestamptz created_at
    }

    markets {
        bigserial id PK
        text source
        text source_id
        text title
        text category
        text status
        timestamptz close_time
        bigint resolved_outcome_id FK
        text image_url
        float8 volume_24h
        text description
        text context_description
        timestamptz game_start_time
        timestamptz created_at
        timestamptz updated_at
    }

    outcomes {
        bigserial id PK
        bigint market_id FK
        text title
        bigint odds_milli
        bigint max_liability_nano
        bigint total_stake_nano
        bigint total_payout_nano
        int sort_order
        timestamptz created_at
    }

    bets {
        bigserial id PK
        bigint user_id
        bigint market_id FK
        bigint outcome_id FK
        bigint stake_nano
        bigint odds_milli
        bigint payout_nano
        text status
        bigint ledger_tx_place FK
        bigint ledger_tx_settle FK
        timestamptz placed_at
        timestamptz settled_at
    }

    star_deposits {
        bigserial id PK
        bigint user_id FK
        text telegram_payment_charge_id UK
        bigint stars
        bigint credited_nano
        bigint ton_usd_milli
        bigint ledger_tx_id FK
        timestamptz created_at
    }

    ton_deposits {
        bigserial id PK
        bigint user_id FK
        text tx_hash UK
        bigint amount_nano
        bigint ledger_tx_id FK
        timestamptz created_at
    }

    withdrawals {
        bigserial id PK
        bigint user_id FK
        text to_address
        bigint amount_nano
        bigint fee_nano
        bigint send_nano
        text status
        text tx_hash
        bigint ledger_tx_id FK
        text error
        timestamptz created_at
        timestamptz sent_at
    }

    rocket_rounds {
        bigserial id PK
        text server_seed_hash
        bytea server_seed
        bigint crash_multiplier_milli
        text status
        timestamptz created_at
        timestamptz started_at
        timestamptz crashed_at
    }

    rocket_bets {
        bigserial id PK
        bigint round_id FK
        bigint user_id FK
        bigint stake_nano
        bigint cashout_multiplier_milli
        bigint payout_nano
        text status
        bigint ledger_tx_place FK
        bigint ledger_tx_settle FK
        timestamptz placed_at
        timestamptz settled_at
    }

    dice_seeds {
        bigint user_id PK,FK
        bytea server_seed
        text server_seed_hash
        text client_seed
        bigint nonce
        timestamptz created_at
        timestamptz rotated_at
    }

    dice_rolls {
        bigserial id PK
        bigint user_id FK
        bigint nonce
        text bet_kind
        smallint bet_target
        bigint stake_nano
        smallint die1
        smallint die2
        smallint sum
        boolean won
        bigint mult_milli
        bigint payout_nano
        bigint ledger_tx_place FK
        bigint ledger_tx_settle FK
        timestamptz created_at
    }

    case_seeds {
        bigint user_id PK,FK
        bytea server_seed
        text server_seed_hash
        text client_seed
        bigint nonce
        timestamptz created_at
        timestamptz rotated_at
    }

    case_spins {
        bigserial id PK
        bigint user_id FK
        bigint nonce
        bigint stake_nano
        smallint prize_index
        text rarity
        bigint mult_milli
        bigint payout_nano
        bigint ledger_tx_place FK
        bigint ledger_tx_settle FK
        timestamptz created_at
    }

    basket_seeds {
        bigint user_id PK,FK
        bytea server_seed
        text server_seed_hash
        text client_seed
        bigint nonce
        timestamptz created_at
        timestamptz rotated_at
    }

    basket_throws {
        bigserial id PK
        bigint user_id FK
        bigint nonce
        bigint stake_nano
        smallint roll
        boolean hit
        bigint mult_milli
        bigint payout_nano
        bigint ledger_tx_place FK
        bigint ledger_tx_settle FK
        timestamptz created_at
    }

    ledger_transactions ||--o{ ledger_entries : "contains"
    accounts ||--o{ ledger_entries : "affected by"

    markets ||--o{ outcomes : "has"
    markets ||--o{ bets : "receives"
    outcomes ||--o{ bets : "selected by"
    ledger_transactions ||--o{ bets : "place / settle"

    users ||--o{ star_deposits : "credits"
    ledger_transactions ||--o{ star_deposits : "booked by"

    users ||--o{ ton_deposits : "credits"
    ledger_transactions ||--o{ ton_deposits : "booked by"

    users ||--o{ withdrawals : "requests"
    ledger_transactions ||--o{ withdrawals : "debited by"

    rocket_rounds ||--o{ rocket_bets : "contains"
    users ||--o{ rocket_bets : "places"
    ledger_transactions ||--o{ rocket_bets : "place / settle"

    users ||--o| dice_seeds : "owns seed"
    users ||--o{ dice_rolls : "plays"
    ledger_transactions ||--o{ dice_rolls : "place / settle"

    users ||--o| case_seeds : "owns seed"
    users ||--o{ case_spins : "opens"
    ledger_transactions ||--o{ case_spins : "place / settle"

    users ||--o| basket_seeds : "owns seed"
    users ||--o{ basket_throws : "shoots"
    ledger_transactions ||--o{ basket_throws : "place / settle"
```

> Two additional operational tables exist outside the domain graph:
> - `schema_migrations (version text PK, applied_at timestamptz)` — managed by `internal/db/migrate.go`.
> - `audit_log (id bigserial PK, actor text, action text, entity text, details jsonb, created_at timestamptz)` — created in `0001_init_ledger.sql` for administrative audit events.

## Key Tables & Constraints

### Core Ledger (`0001`, `0004`, `0014`)

- **`accounts`**: Stores every system singleton account (`owner_user_id IS NULL`, enforced by partial unique index `accounts_system_singleton`) and per-user balance account (`owner_user_id IS NOT NULL`, enforced by `accounts_user_acct_unique`). Enforces `CHECK (allow_negative OR balance_nano >= 0)`.
- **`ledger_transactions`**: Header record for each atomic money movement (`kind`, `reference`, optional `UNIQUE idempotency_key`, `metadata`).
- **`ledger_entries`**: Individual debit/credit legs (`CHECK (amount_nano <> 0)`). Guarded by deferred trigger `trg_assert_tx_balanced` (`AFTER INSERT`, `DEFERRABLE INITIALLY DEFERRED`) which aborts the transaction if `SUM(amount_nano) <> 0`.

### Users & Payments (`0003`, `0004`, `0005`, `0007`, `0011`)

- **`users`**: Primary key is the Telegram numeric user ID. `ton_deposit_memo` has a partial unique index (`WHERE ton_deposit_memo IS NOT NULL`) mapping inbound TON transfer comments to users.
- **`star_deposits`**: One row per credited Telegram Stars payment, deduplicated by `UNIQUE (telegram_payment_charge_id)` and storing `ton_usd_milli` (live TON/USD × 1000) for Fragment payout reconciliation.
- **`ton_deposits`**: One row per credited inbound on-chain TON transfer, deduplicated by `UNIQUE (tx_hash)`.
- **`withdrawals`**: Payout queue (`pending` → `sending` → `sent` | `failed`) with a partial index `withdrawals_pending_idx ON withdrawals (id) WHERE status = 'pending'` specifically tuned for the worker's `FOR UPDATE SKIP LOCKED` claim query.

### Prediction Markets (`0002`, `0006`, `0008`, `0009`, `0010`)

- **`markets`**: Mirrors Polymarket markets (`source = 'polymarket'`, `source_id = conditionId`, unique via partial index `markets_source_ext`) alongside optional manual markets (`source = 'manual'`). Stores status (`OPEN`, `CLOSED`, `RESOLVING`, `RESOLVED`, `CANCELLED`), `volume_24h`, `image_url`, `description`, `context_description`, and `game_start_time`.
- **`outcomes`**: Possible results for each market. Decimal odds are stored as integer `odds_milli > 1000` (e.g. `2500` = `2.50×`). Tracks running `total_stake_nano`, `total_payout_nano`, and optional `max_liability_nano`.
- **`bets`**: Fixed-odds user bets (`PLACED`, `WON`, `LOST`, `VOID`) linked to both `ledger_tx_place` and `ledger_tx_settle`. Stores snapshot `odds_milli` and `payout_nano` at placement time so subsequent Polymarket odds refreshes never affect existing bets. Note that `bets.user_id` is stored as a bare `bigint` (created in `0002` before `users` was added in `0003`).

### Provably-Fair Games (`0012`, `0013`, `0015`, `0016`, `0017`)

- **`rocket_rounds` & `rocket_bets`**: Shared crash rounds (`BETTING` → `FLYING` → `CRASHED`) with `server_seed_hash` published upfront and `server_seed` written on crash. `rocket_bets` enforces `UNIQUE (round_id, user_id)` for one bet per user per round.
- **`dice_seeds` & `dice_rolls`**: Per-user seed state (`server_seed`, `server_seed_hash`, `client_seed`, `nonce`) and roll history (`die1`, `die2`, `sum`, `bet_kind`, `bet_target`, `won`, `mult_milli`, `payout_nano`).
- **`case_seeds` & `case_spins`**: Per-user seed state and case-opening history (`stake_nano` renamed from `price_nano` in `0016`, `prize_index`, `rarity`, `mult_milli`, `payout_nano`).
- **`basket_seeds` & `basket_throws`**: Per-user seed state and shot history (`roll`, `hit`, `mult_milli`, `payout_nano`).
