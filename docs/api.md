# HTTP API Reference

All routes are defined in [`internal/httpapi/server.go`](../internal/httpapi/server.go) using Go's `net/http` method-based `ServeMux`.

## Authentication & Request Rules

- **Telegram Mini App Auth (`TMA`)**:
  - Pass `Authorization: tma <initData>` on HTTP requests.
  - `GET /api/rocket/stream` also accepts `?auth=<initData>` because browser `EventSource` cannot send custom headers.
  - The server validates the HMAC-SHA256 signature against `TG_BOT_TOKEN` in constant time and enforces a 24-hour `auth_date` expiry (`internal/httpapi/auth.go`).
  - The user identity is always derived from the verified `initData` payload — never from the request body.
  - For local development without a bot token (`TG_BOT_TOKEN == ""`), `DEV_USER_ID` provides a fallback identity, or `ALLOW_INSECURE_INITDATA=1` parses `initData` without signature verification. Neither fallback is active when `TG_BOT_TOKEN` is set.
- **Telegram Webhook Auth (`Webhook Secret`)**:
  - `POST /api/tg/webhook` requires `X-Telegram-Bot-Api-Secret-Token` matching `TG_WEBHOOK_SECRET` (constant-time compare). Fails closed (`401`) if `TG_WEBHOOK_SECRET` is empty.
- **Body Limit & CORS**:
  - All request bodies are capped at **64 KiB** (`http.MaxBytesReader`).
  - CORS allows `GET, POST, OPTIONS` and headers `Authorization, Content-Type` for `WEB_ORIGIN`.
- **Error Format**:
  - JSON errors return `{"error": "<message>"}`. Disabled optional subsystems (Stars, TON deposits, withdrawals, or individual games) return `503 Service Unavailable`.

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | None | Liveness probe; returns `200 OK` with plain text `ok`. |
| `GET` | `/api/me` | TMA | Ensures the user's `USER_BALANCE` account exists (granting one-time `SIGNUP_BONUS_NANO` if configured) and returns `{user_id, balance_nano, withdraw_enabled, min_withdraw_nano, withdraw_fee_nano}`. |
| `GET` | `/api/markets` | TMA | Lists all `OPEN` prediction markets ordered by `volume_24h DESC` with their outcomes (`odds_milli`) and metadata; hides generic shared Polymarket images reused by more than 2 markets. |
| `GET` | `/api/bets` | TMA | Lists the authenticated user's prediction market bets (`PLACED`, `WON`, `LOST`, `VOID`), newest first, joined with market and outcome details. |
| `POST` | `/api/bets` | TMA | Places a fixed-odds bet (`{outcome_id, stake_nano}`). Min stake `0.1 TON`; atomically escrows stake and reserves house profit; enforces one active `PLACED` bet per market per user (`409 Conflict` if already bet). |
| `POST` | `/api/deposit/stars/invoice` | TMA | Creates a Telegram Stars (`XTR`) invoice link via Bot API (`{stars}`, range `50..1,000,000`). Returns `{link}` for `Telegram.WebApp.openInvoice`. Does not credit balance directly. |
| `GET` | `/api/deposit/stars/quote` | TMA | Query param `?stars=<n>` (`50..1,000,000`). Returns `{stars, ton_nano}` showing the live TON equivalent at the current CoinGecko TON/USD rate (`0.013 USD/star * 0.90 buffer`). |
| `GET` | `/api/deposit/ton/address` | TMA | Assigns (if absent) and returns the house TON deposit address, the user's unique 8-char memo, and `min_nano` (`0.1 TON`) for TON Connect transfers. |
| `POST` | `/api/withdraw` | TMA | Requests an on-chain TON withdrawal (`{to_address, amount_nano}`). Validates address and minimum (`1 TON`), atomically debits `USER_BALANCE` (`fee_nano = 0.05 TON`), queues a `pending` payout, and returns `{id, status, amount_nano, fee_nano, send_nano}`. |
| `GET` | `/api/rocket/state` | TMA | Returns a one-shot JSON snapshot of the current Rocket crash round (`phase`, `round_id`, `multiplier_milli`, `seed_hash`, `time_left_ms`, `history`, `server_now_ms`, plus `crash_milli`/`seed` only when `CRASHED`). |
| `GET` | `/api/rocket/stream` | TMA (header or `?auth=`) | Long-lived Server-Sent Events (`text/event-stream`) stream pushing Rocket round snapshots immediately on connect, every `100ms` during `FLYING`, and every `500ms` during `BETTING`/`CRASHED`. Clears the HTTP write deadline. |
| `POST` | `/api/rocket/bet` | TMA | Locks `{stake_nano}` into the active Rocket round during `BETTING` (one bet per user per round, min `0.1 TON`). Returns `{round_id, bet_id}`. |
| `POST` | `/api/rocket/cashout` | TMA | Cashes out the user's active Rocket bet at the server-computed live multiplier during `FLYING`. Atomically settles escrow + treasury profit and returns `{multiplier_milli, payout_nano}`. |
| `GET` | `/api/dice/state` | TMA | Initializes (if absent) and returns the user's Dice seed commitment (`server_seed_hash`, `client_seed`, `nonce`), house edge (`edge_bp`), stake bounds, multiplier table (`mult_low`, `mult_high`, `mult_exact`), and last 15 rolls. |
| `POST` | `/api/dice/roll` | TMA | Plays one instant two-dice roll (`{bet_kind: "low"\|"high"\|"exact", bet_target: 2..12, stake_nano}`). Increments nonce, derives dice via HMAC-SHA256, settles ledger atomically, and returns roll details + updated `balance_nano`. |
| `POST` | `/api/dice/rotate` | TMA | Rotates the user's Dice server seed (optional `{client_seed}`). Reveals `old_server_seed` and `rolled_nonce`, commits a new `server_seed_hash`, and resets `nonce` to `0`. |
| `GET` | `/api/case/state` | TMA | Initializes (if absent) and returns the user's Cases seed commitment, stake bounds, public prize tiers (`rarity`, `mult_milli` — weights stay server-side), and last 15 spins. |
| `POST` | `/api/case/open` | TMA | Plays one instant case spin (`{stake_nano}`). Increments nonce, draws weighted prize (`0×`..`200×`), settles ledger atomically, and returns spin result + updated `balance_nano`. |
| `POST` | `/api/case/rotate` | TMA | Rotates the user's Cases server seed (optional `{client_seed}`). Reveals `old_server_seed` and `spun_nonce`, commits a new `server_seed_hash`, and resets `nonce` to `0`. |
| `GET` | `/api/basket/state` | TMA | Initializes (if absent) and returns the user's Basketball seed commitment, `hit_prob_bp` (`5000` = 50%), winning score tiers (`1.5×`, `4×`), stake bounds, and last 15 throws. |
| `POST` | `/api/basket/throw` | TMA | Plays one instant basketball shot (`{stake_nano}`). Increments nonce, draws outcome + Lottie animation (`anim`), settles ledger atomically, and returns throw result + updated `balance_nano`. |
| `POST` | `/api/basket/rotate` | TMA | Rotates the user's Basketball server seed (optional `{client_seed}`). Reveals `old_server_seed` and `thrown_nonce`, commits a new `server_seed_hash`, and resets `nonce` to `0`. |
| `POST` | `/api/tg/webhook` | Webhook Secret | Receives Telegram Bot API updates: approves `pre_checkout_query` via `answerPreCheckoutQuery`, and credits `XTR` `successful_payment` messages idempotently via `deposits.CreditStars`. |
