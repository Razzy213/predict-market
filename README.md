<div align="center">

<h1>Predict Market</h1>

**A Telegram Mini App prediction market on real-world events (Polymarket odds, auto-settled) plus four provably-fair instant games — full-stack React + Go + PostgreSQL.**

[![CI](https://github.com/Razzy213/predict-market/actions/workflows/ci.yml/badge.svg)](https://github.com/Razzy213/predict-market/actions/workflows/ci.yml)
[![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Postgres](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![TON](https://img.shields.io/badge/TON-Connect-0098EA?logo=ton&logoColor=white)](https://ton.org/)
[![License](https://img.shields.io/badge/license-all%20rights%20reserved-red)](LICENSE)

https://github.com/user-attachments/assets/c1e893a7-4f0d-40ae-ab43-213c5202e625

</div>

---

## Screenshots

| Markets Feed | Place a Bet | My Bets | Rocket (Crash) |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/01-markets.png" width="190" alt="Markets feed" /> | <img src="docs/screenshots/02-bet-modal.png" width="190" alt="Place a bet modal" /> | <img src="docs/screenshots/03-my-bets.png" width="190" alt="My bets tab" /> | <img src="docs/screenshots/04-rocket.png" width="190" alt="Rocket crash game" /> |

| Dice | Cases | Basketball | Profile |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/05-dice.png" width="190" alt="Dice game" /> | <img src="docs/screenshots/06-cases.png" width="190" alt="Cases game" /> | <img src="docs/screenshots/07-basketball.png" width="190" alt="Basketball game" /> | <img src="docs/screenshots/08-profile.png" width="190" alt="Profile tab" /> |

## Team

- **Artem** ([@chigerartem](https://github.com/chigerartem)) — Original author & full-stack engineer (Go backend, double-entry ledger, Polymarket & TON integrations, provably-fair game engines, React Mini App).
- **Octavian** ([@Razzy213](https://github.com/Razzy213)) — Documentation, architecture, QA, demo & presentation.

## Documentation

Detailed technical docs with Mermaid diagrams derived directly from the codebase:

- [**System Architecture**](docs/architecture.md) — Component diagram, background workers (Polymarket ingest & resolver, TON watcher & sender, Rocket loop), auth boundaries, and startup lifecycle.
- [**Money Flow & Ledger**](docs/money-flow.md) — Double-entry chart of accounts, posting matrix, and sequence diagrams for market betting/settlement, Telegram Stars deposits, TON deposits, and TON withdrawals.
- [**Database Schema**](docs/database.md) — Full ER diagram across all 17 SQL migrations (`migrations/*.sql`), constraints, deferred triggers, and partial indexes.
- [**Provably Fair Games**](docs/provably-fair.md) — Commit–reveal architecture, exact HMAC-SHA256 math for Rocket, Dice, Cases, and Basketball, plus a standalone verification script.
- [**HTTP API Reference**](docs/api.md) — Complete endpoint table from `internal/httpapi/server.go` with auth requirements, payloads, and error handling.

## Key Engineering Decisions

1. **Double-entry ledger in integer nano-TON (`internal/ledger/ledger.go`, `migrations/0001_init_ledger.sql`)** — Every balance change is posted as a zero-sum set of `int64` nano-TON entries (`1 TON = 1e9`), enforced by a `DEFERRABLE INITIALLY DEFERRED` PostgreSQL constraint trigger (`trg_assert_tx_balanced`) and a non-negative `CHECK` on accounts (`allow_negative OR balance_nano >= 0`). Payouts multiply in `math/big.Int` with an `int64` overflow guard, and `PostTx` sorts legs by ascending `AccountID` to eliminate deadlocks under concurrent writes.
2. **Server-Sent Events (SSE) over WebSockets for Rocket (`internal/httpapi/server.go`, `internal/rocket/engine.go`)** — Live flight updates are purely server-to-client broadcasts while betting and cashout are standard authenticated `POST` requests. SSE uses stdlib `net/http` with zero extra dependencies, clears only the stream's write deadline via `http.ResponseController`, disables proxy buffering (`X-Accel-Buffering: no`), and uses a non-blocking hub (`select { case ch <- msg: default: }`) so slow mobile clients never stall the shared round loop.
3. **Database row locks (`FOR UPDATE` & `FOR UPDATE SKIP LOCKED`) instead of in-memory mutexes for money paths** — `betting.PlaceBet` locks `outcomes` and `markets` together (`FOR UPDATE OF o, m`) to enforce one active bet per market per user even under concurrent requests to opposing outcomes; `rocket.Store.Cashout` and `CrashRound` lock `rocket_bets` rows so a bet cannot simultaneously cash out and bust; `withdrawals.claimPending` uses `FOR UPDATE SKIP LOCKED` to claim pending payouts without worker contention.
4. **Multi-layer payment idempotency and fail-closed boundaries (`internal/deposits/`, `internal/withdrawals/`, `internal/httpapi/server.go`)** — The Stars webhook rejects requests unless `X-Telegram-Bot-Api-Secret-Token` matches in constant time (fail-closed if unset), refuses CoinGecko TON/USD quotes older than 30 minutes, and deduplicates credits via both `UNIQUE (telegram_payment_charge_id)` and ledger idempotency key `stars:<chargeID>`. TON deposits credit the actual confirmed on-chain amount matched by an 8-character look-alike-free memo (`tx_hash` unique), and failed withdrawal broadcasts are marked `failed` without auto-reversing the ledger so uncertain broadcasts never cause double payouts.
5. **Deterministic integer-only provably-fair derivation (`internal/rocket/fair.go`, `internal/dice/fair.go`)** — Rocket derives its crash point from the first 52 bits of `HMAC-SHA256(server_seed, uint64_be(round_id))` using pure `big.Int` division; Dice splits `HMAC-SHA256(server_seed, "{client_seed}:{nonce}")` into two 16-byte halves and uses rejection sampling (`byte < 252`) to eliminate modulo bias. Every outcome is cross-platform reproducible once the seed is revealed.
6. **Dependency-light Go binary with advisory-locked embedded migrations (`cmd/api/main.go`, `internal/db/migrate.go`)** — The entire backend relies on just two direct third-party dependencies (`pgx/v5` and `tonutils-go`) plus the Go standard library. SQL migrations are embedded into the binary (`migrations/migrations.go`) and serialized via `pg_advisory_lock(8274013)`, while optional external integrations (TON hot wallet, Stars bot, individual games) degrade gracefully without blocking startup.
7. **Eagerly mounted Mini App with zero-backend demo mode (`web/src/App.tsx`, `web/src/realapi.ts`, `web/src/demo.ts`)** — All four tabs stay mounted in the DOM and Lottie animations / PNG tiles prefetch at startup for zero-spinner navigation inside Telegram. Running Vite with `--mode demo` (`VITE_DEMO=true`) routes all API and SSE calls to a `localStorage`-backed client mock that tree-shakes completely out of production builds.

---

## What is this

**Predict Market** is a Telegram Mini App where users bet — in **TON** — on real-world
events and play instant casino games. It opens from a Telegram bot, authenticates with
Telegram Mini App `initData`, and runs two things side by side:

- **A prediction market.** Open markets are mirrored from **Polymarket** (sports, crypto,
  politics, economy, …) with odds derived from Polymarket's implied probabilities (configurable `HOUSE_EDGE`, default 5% on profit). A bet moves the
  stake into escrow against the house; a resolver settles each market automatically from
  the public Polymarket result. One active bet per event — no hedging, no doubling down.
- **Four provably-fair games.** **Rocket** (a real-time crash game over SSE), **Dice**,
  **Cases** (CS:GO-style), and **Basketball** — each instant, each verifiable from a
  committed server seed.

The money layer is a **double-entry ledger** in integer nano-TON: every deposit, bet,
payout and withdrawal is a balanced transaction, so balances are always reconcilable and
the house can't pay out what it can't cover. Deposits are **TON** (via TON Connect) or
**Telegram Stars**; TON withdrawals are sent on-chain from a hot wallet by a background
worker.

The frontend is a **React + TypeScript** Mini App; the backend is a dependency-light **Go**
service (`net/http` + `pgx` + PostgreSQL). The whole thing is wired together with Docker
Compose behind nginx.

## Demo

The clip above is a phone screen-recording of the live Telegram Mini App. It validates
Telegram `initData`, so it runs inside the Telegram client rather than a normal browser
tab.

For development the UI can also run against an in-browser mock backend
([`web/src/demo.ts`](web/src/demo.ts)) with `npm run dev -- --mode demo` — no server
needed (markets, betting, all four games and balances are simulated).

## Features

- 🎯 **Prediction market on Polymarket odds** — open markets mirrored by category, priced from live Polymarket implied probabilities; bets settle automatically from public results.
- 🚫 **One bet per event** — a row-locked check enforces a single active bet per market per user (no two-sided hedging, no doubling), surfaced in the feed so you can't even try.
- 🚀 **Rocket (crash)** — a live multiplier streamed over **Server-Sent Events**; cash out before it busts. Provably-fair crash point from a committed seed.
- 🎲 **Dice · 🟪 Cases · 🏀 Basketball** — instant single-player games with their own odds/RTP and animated outcomes (Lottie), each verifiable.
- 🔐 **Provably fair** — every game outcome derives from a server seed committed (hashed) before play and revealed on rotation, so results can't be altered after the fact.
- 💎 **TON + Stars deposits** — top up from any wallet via **TON Connect**, or pay with **Telegram Stars** (invoice → credited on the payment webhook at the live rate).
- 🏦 **On-chain TON withdrawals** — a request debits the balance atomically and a background sender broadcasts the transfer from the house hot wallet (idempotent, fail-safe).
- 🧾 **Double-entry ledger** — escrow + liability-reserve + treasury accounts in integer nano-TON; every movement is a balanced, idempotent transaction with a non-negative balance check that can't be raced.
- 🛡️ **Telegram-native auth** — every request is authenticated by validating Mini App `initData` (HMAC-SHA256) against the bot token; no passwords.
- ⚡ **Eager, instant UI** — all tabs mount up front and Lottie animations are prefetched, so navigation is instant and games start with no load spinner.

## How it works

```mermaid
flowchart LR
  subgraph TG[Telegram]
    U[User] --> MA[Mini App<br/>React + TS]
    BOT[Bot / Stars invoices]
  end
  MA -- "initData (HMAC)" --> API[Go API<br/>net/http]
  MA -- "SSE: rocket stream" --> API
  API --> L[(Double-entry ledger<br/>PostgreSQL)]
  API --> GAMES[Provably-fair engines<br/>rocket / dice / case / basket]
  POLY[Polymarket Gamma API] -- ingest --> API
  API -- resolver --> L
  WATCH[TON watcher] --> L
  L --> SENDER[TON sender<br/>hot wallet]
  SENDER --> CHAIN[(TON blockchain)]
  BOT -- "successful_payment webhook" --> API
```

- **Markets:** a background ingester pulls top Polymarket markets (by volume, filtered by 24h volume), stores them with their outcomes/odds, and an independent resolver settles each one from the public result.
- **Betting:** `PlaceBet` moves the stake to escrow and reserves the house's potential payout in **one transaction**, rejecting the bet if the user can't cover it — and enforcing the one-active-bet-per-market rule under a row lock.
- **Games:** each game commits to a hashed server seed, then derives outcomes deterministically per incrementing nonce; rotating the seed reveals the old one for verification.
- **Money in/out:** Stars credit on the Bot API payment webhook; TON deposits are matched by a per-user memo by an on-chain watcher; withdrawals are queued and broadcast by a sender worker.

## Tech stack

| Layer        | Tech |
|--------------|------|
| Mini App     | React 18, TypeScript (strict), Vite 6, Tailwind CSS 3, lottie-web, TON Connect UI, a tiny custom i18n |
| API          | Go 1.26, `net/http` (method routing), `pgx` v5 |
| Data         | PostgreSQL 16, embedded SQL migrations (advisory-lock migrator), double-entry ledger |
| Real-time    | Server-Sent Events (rocket round stream) |
| Payments     | TON (`tonutils-go`, TON Connect), Telegram Stars (Bot API invoices) |
| Auth         | Telegram Mini App `initData` (HMAC-SHA256) |
| Ops          | Docker Compose, nginx (SPA + gzip + immutable asset cache), GitHub Actions (CI) |

## Project structure

```
.
├── cmd/api/            # Go entrypoint (HTTP server + workers wiring)
├── cmd/migrate/        # Standalone DB migration runner
├── cmd/seed/           # Treasury capitalization + sample market seeder
├── docs/               # Technical documentation, Mermaid diagrams & screenshots
├── internal/
│   ├── httpapi/        # routes, handlers, Telegram initData auth
│   ├── ledger/         # double-entry ledger (accounts, postings)
│   ├── betting/        # place / settle bets against the house
│   ├── markets/        # market + outcome storage
│   ├── polymarket/     # Gamma API ingest + resolver
│   ├── deposits/       # Stars + TON crediting + signup bonus
│   ├── withdrawals/    # TON payout queue
│   ├── rates/          # CoinGecko TON/USD live rate cache
│   ├── ton/            # on-chain watcher + V4R2 hot-wallet sender
│   ├── tg/             # Telegram Bot API client
│   └── rocket | dice | casegame | basket/   # provably-fair game engines
├── migrations/         # embedded SQL migrations (0001..0017)
├── web/                # React + TS Mini App (src/demo.ts = in-browser mock)
├── Dockerfile.api
└── docker-compose.yml
```

## Quick start

### 1. Run the UI without a backend (mock mode)
```bash
cd web
npm install
npm run dev -- --mode demo      # mock backend in src/demo.ts, no server needed
```

### 2. Run the backend (Go API + Postgres)
```bash
cp .env.example .env             # set DATABASE_URL, TG_BOT_TOKEN, …
docker compose up -d             # Postgres on :55432
go run ./cmd/api                 # API on :8000 (DEV_USER_ID=1 to skip Telegram auth)
```

### 3. Run the frontend against that API
```bash
cd web
npm install
VITE_API_BASE=http://localhost:8000 npm run dev
```

## Configuration

Backend config is read from the environment (see [`.env.example`](.env.example)) — bot
token, `DATABASE_URL`, the Stars→TON rate buffer, the TON deposit address and the
(optional) hot-wallet mnemonic that enables withdrawals. The frontend takes `VITE_API_BASE`
at build time; `--mode demo` swaps the backend for the in-browser mock (`src/demo.ts`).

## Provably fair

Each game publishes a **SHA-256 hash of a server seed** before you play. Outcomes are
derived deterministically from the server seed, your client seed and an incrementing
nonce, so a single play can't be cherry-picked. Rotating the seed **reveals the previous
seed**, so every past outcome under it can be recomputed and checked. Market bets don't
need this — they settle from public Polymarket results. See [docs/provably-fair.md](docs/provably-fair.md) for exact formulas and a verification script.

## Security

Money correctness and account safety are the priority. Key measures:

- **Telegram-native auth** — every API call validates Mini App `initData` (HMAC-SHA256) against the bot token, in constant time, with an expiry window. The user id is always taken from the verified payload, never from the request body — no IDOR.
- **Authenticated, idempotent payments webhook** — the Stars `successful_payment` webhook is rejected unless it carries Telegram's secret token (fail-closed), and each payment is credited exactly once, keyed on the Telegram charge id.
- **Double-entry ledger with DB-enforced invariants** — balances move only through balanced postings; a deferred constraint trigger enforces zero-sum per transaction and a non-negative `CHECK` makes "insufficient funds" races safe without optimistic retries. Every credit and settlement carries an idempotency key.
- **Race-safe settlement & cash-out** — market settlement, rocket cash-out vs. crash, and withdrawals use `SELECT … FOR UPDATE` row locks plus status guards, so a bet can't be paid twice and a round can't both cash out and bust.
- **Integer-only money** — amounts are integer nano-TON (no floats); payout math runs in `big.Int` with an overflow guard.
- **Deposits credit the real amount** — TON by on-chain value matched to a per-user memo (idempotent by tx hash); Stars valued at a live, staleness-guarded rate.
- **Defense in depth** — parameterized SQL throughout (no injection), capped request bodies (64 KiB), a bounded connection pool (max 25), and secrets only from the environment and scrubbed from logs.

## Tests & CI

- **Go:** `go test -p 1 ./...` covers the ledger invariants, bet lifecycle (win / lose, the one-bet rule), withdrawals, Stars deposits, Polymarket categorization, initData auth, and each game's fairness/RTP math. `go vet` + `gofmt` are clean.
- **Web:** `npm run typecheck` (strict TS) + `npm run build`.
- **CI:** [GitHub Actions](https://github.com/Razzy213/predict-market/actions/workflows/ci.yml) runs both on every push/PR.

## License

All rights reserved — published for portfolio review only. See [LICENSE](LICENSE).
