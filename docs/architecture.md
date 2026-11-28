# System Architecture

Predict Market is a Telegram Mini App built as a single dependency-light Go service (`cmd/api`) backed by PostgreSQL 16 and served to a React + TypeScript single-page application (`web/`). All financial state flows through an embedded double-entry ledger, and long-running background workers run inside the API process as independent goroutines.

## High-Level Component Diagram

```mermaid
flowchart TB
    subgraph Client["Telegram Client"]
        U["User"] --> MA["Telegram Mini App<br/>React 18 + TS + Tailwind"]
        WALLET["User TON Wallet<br/>(TON Connect)"]
    end

    subgraph External["External APIs & Blockchain"]
        TGAPI["Telegram Bot API<br/>(Stars invoices + webhook)"]
        GAMMA["Polymarket Gamma API<br/>(markets + resolution)"]
        COINGECKO["CoinGecko API<br/>(live TON/USD rate)"]
        TONCENTER["Toncenter API v2<br/>(inbound tx polling)"]
        LITESRV["TON Mainnet Liteservers<br/>(V4R2 hot wallet tx)"]
    end

    subgraph Backend["Go API Process (cmd/api)"]
        HTTP["HTTP Server (net/http)<br/>internal/httpapi"]
        AUTH["Auth Middleware<br/>HMAC-SHA256 initData"]
        RATES["Rate Cache<br/>internal/rates"]

        subgraph Engines["Domain & Game Engines"]
            BET["Betting Engine<br/>internal/betting"]
            MKTS["Markets Store<br/>internal/markets"]
            GAMES["Instant Games<br/>dice / casegame / basket"]
            ROCKET["Rocket Engine + SSE Hub<br/>internal/rocket"]
            DEP["Deposits<br/>internal/deposits"]
            WD["Withdrawals<br/>internal/withdrawals"]
            LEDGER["Double-Entry Ledger<br/>internal/ledger"]
        end

        subgraph Workers["Background Workers (goroutines)"]
            W_INGEST["Polymarket Ingest<br/>(default 600s)"]
            W_RESOLVE["Polymarket Resolver<br/>(default 300s)"]
            W_WATCH["TON Watcher<br/>(default 20s)"]
            W_SEND["TON Sender<br/>(default 15s)"]
        end
    end

    DB[("PostgreSQL 16<br/>Ledger, Markets, Bets,<br/>Deposits, Withdrawals, Games")]

    MA -- "HTTPS JSON + Authorization: tma" --> AUTH
    MA -- "SSE /api/rocket/stream?auth=..." --> AUTH
    AUTH --> HTTP
    HTTP --> BET
    HTTP --> MKTS
    HTTP --> GAMES
    HTTP --> ROCKET
    HTTP --> DEP
    HTTP --> WD
    HTTP -- "createInvoiceLink / answerPreCheckoutQuery" --> TGAPI
    TGAPI -- "POST /api/tg/webhook<br/>(X-Telegram-Bot-Api-Secret-Token)" --> HTTP

    HTTP --> RATES
    RATES -- "5m cache / 30m max stale" --> COINGECKO

    U -- "TON transfer + 8-char memo" --> WALLET
    WALLET -- "On-chain TON" --> TONCENTER

    W_INGEST -- "GET /markets (paginated)" --> GAMMA
    W_INGEST -- "UpsertExternal + CloseStale" --> MKTS
    W_RESOLVE -- "GET /markets?condition_ids=...&closed=true" --> GAMMA
    W_RESOLVE -- "SettleMarket" --> BET
    W_WATCH -- "GET /getTransactions" --> TONCENTER
    W_WATCH -- "CreditTON (by memo + tx_hash)" --> DEP
    W_SEND -- "ProcessPending (SKIP LOCKED)" --> WD
    W_SEND -- "SendWaitTransaction (V4R2)" --> LITESRV

    BET --> LEDGER
    GAMES --> LEDGER
    ROCKET --> LEDGER
    DEP --> LEDGER
    WD --> LEDGER

    LEDGER --> DB
    MKTS --> DB
    BET --> DB
    GAMES --> DB
    ROCKET --> DB
    DEP --> DB
    WD --> DB
```

## Components Overview

### 1. Entrypoint & Startup Lifecycle (`cmd/api/main.go`)

At startup, `cmd/api` performs the following sequence:

1. **Embedded SQL migrations (`internal/db/migrate.go`)**: Acquires PostgreSQL session advisory lock `8274013` so concurrent instances cannot race, executes unapplied `migrations/*.sql` files inside individual transactions, and records versions in `schema_migrations`.
2. **Bounded connection pool (`internal/db/db.go`)**: Opens a `pgxpool` capped at `MaxConns = 25` so abusive traffic cannot exhaust database connections.
3. **Optional subsystem wiring**: Enables or disables features gracefully based on environment variables:
   - `TG_BOT_TOKEN` + `TG_WEBHOOK_URL` / `TG_WEBHOOK_SECRET` → Telegram Bot API client (`internal/tg`) and Stars webhook registration.
   - `TON_DEPOSIT_ADDRESS` → TON deposit endpoint and `ton.Watcher` loop.
   - `TON_HOT_WALLET_MNEMONIC` → connects to TON mainnet liteservers (`ton.NewSender`, wallet version V4R2) and starts the withdrawal worker. Failure to initialize disables withdrawals rather than crashing the API.
   - `ROCKET_ENABLED`, `DICE_ENABLED`, `CASE_ENABLED`, `BASKET_ENABLED` → initializes each game's `Store` (and `rocket.Engine` background loop).
4. **HTTP server**: Listens on `PORT` (default `8000`) with `ReadTimeout: 15s` and `WriteTimeout: 15s`. The SSE endpoint (`/api/rocket/stream`) clears its per-connection write deadline via `http.ResponseController.SetWriteDeadline(time.Time{})`.

Auxiliary CLI binaries live in:
- `cmd/migrate/main.go` — applies pending migrations standalone.
- `cmd/seed/main.go` — idempotently capitalizes `HOUSE_TREASURY` with 100,000 TON (if empty) and inserts sample manual markets (if none exist).

### 2. HTTP Layer & Security (`internal/httpapi/`)

- **Routing (`server.go`)**: Uses Go's stdlib `http.NewServeMux` method+path routing (`GET /api/...`, `POST /api/...`) wrapped in a CORS + body-limit middleware (`http.MaxBytesReader` capped at 64 KiB).
- **Telegram Mini App auth (`auth.go`)**: Every `/api/*` user route validates `initData` via constant-time HMAC-SHA256 using secret key `HMAC-SHA256("WebAppData", TG_BOT_TOKEN)` and enforces a 24-hour `auth_date` expiry window. The verified Telegram user is upserted into `users`, and their ID is passed to handlers (never read from request bodies).
  - Standard requests send `Authorization: tma <initData>`.
  - `GET /api/rocket/stream` also accepts `?auth=<initData>` because the browser `EventSource` API cannot set custom headers.
  - `DEV_USER_ID` fallback is honored **only** when `TG_BOT_TOKEN == ""` (preventing accidental auth bypass in production).
- **Telegram webhook (`POST /api/tg/webhook`)**: Authenticated fail-closed via constant-time comparison of `X-Telegram-Bot-Api-Secret-Token` against `TG_WEBHOOK_SECRET`. If no secret is configured, all webhook calls receive `401 Unauthorized`.

### 3. Background Workers

| Worker | Package | Default Interval | Trigger / Data Source | Responsibility |
|---|---|---|---|---|
| **Polymarket Ingest** | `internal/polymarket/ingest.go` | `600s` (`POLY_INGEST_INTERVAL_SEC`) | `gamma-api.polymarket.com/markets` (paginated, 100/page) | Filters active order-book markets above `POLY_MIN_VOL24H` (default `50000`) and max probability `<= 0.97`; computes decimal odds with `HOUSE_EDGE` (default `0.05`); categorizes by Polymarket tags with text fallback; upserts into `markets`/`outcomes`; closes stale `OPEN` markets that drop out of the feed. |
| **Polymarket Resolver** | `internal/polymarket/resolver.go` | `300s` (`POLY_RESOLVE_INTERVAL_SEC`) | `gamma-api.polymarket.com/markets?condition_ids=...&closed=true` | Queries only Polymarket markets with active `PLACED` bets; detects resolved markets where one outcome price `>= 0.99`; calls `betting.SettleMarket` to pay winners and collect losing stakes atomically. |
| **TON Watcher** | `internal/ton/watcher.go` | `20s` (`TON_WATCH_INTERVAL_SEC`) | `toncenter.com/api/v2/getTransactions` (limit 30) | Polls the house deposit address for inbound internal transfers `>= 0.1 TON` carrying a text comment; resolves the 8-character memo to a user via `users.ton_deposit_memo`; calls `deposits.CreditTON` idempotently by `tx_hash`. |
| **TON Sender** | `internal/withdrawals/withdrawals.go` + `internal/ton/sender.go` | `15s` (`TON_WITHDRAW_INTERVAL_SEC`) | `withdrawals` table (`status = 'pending'`) | Claims up to 20 pending rows per tick using `FOR UPDATE SKIP LOCKED` → `'sending'`; serializes wallet V4R2 transfers with a mutex (`seqno` ordering); waits for on-chain confirmation via `SendWaitTransaction`; marks `'sent'` with `tx_hash` or `'failed'` without auto-reversing the ledger. |
| **Rocket Round Loop** | `internal/rocket/engine.go` | Continuous (`100ms` flight ticks, `500ms` wait ticks) | In-process goroutine + `rocket_rounds` | Runs the shared crash-game state machine (`BETTING` 5s → `FLYING` until `tCrash` → `CRASHED` 2.5s), broadcasts JSON state frames to SSE subscribers via a non-blocking hub, and settles busted bets on crash. |

### 4. On-Demand Rate Cache (`internal/rates/rates.go`)

Stars deposits are priced in USD by Telegram (`~$0.013` realized per star on Fragment). `rates.Provider` fetches the live TON/USD price from CoinGecko on demand with a 5-minute TTL and a 30-minute maximum staleness window. If CoinGecko is unreachable past 30 minutes, it returns `0`, causing `deposits.CreditStars` to fail with HTTP 500 so Telegram retries the webhook rather than crediting at a stale price.

### 5. Frontend Mini App (`web/src/`)

- **Eager tab mounting (`web/src/App.tsx`)**: All four tabs (`Home`, `MyBets`, `Games`, `Profile`) mount upfront and stay in the DOM (`hidden` when inactive), while `App.tsx` prefetches Lottie JSON animations (`web/src/lottieCache.ts`) and decoded PNGs so tab switching and game starts have zero loading delay.
- **API & Demo Mode (`web/src/realapi.ts`, `web/src/demo.ts`)**: When built or served with `--mode demo` (`VITE_DEMO=true`), every function in `realapi.ts` routes to the in-browser mock store in `demo.ts` (including a simulated `EventSource` for Rocket) backed by `localStorage`. In production builds (`VITE_DEMO` unset), dead demo branches are tree-shaken out and calls target `VITE_API_BASE`.
