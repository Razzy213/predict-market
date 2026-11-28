# Money Flow & Double-Entry Ledger

All balances and monetary calculations in Predict Market use **integer nano-TON** (`1 TON = 1_000_000_000 nano`, `int64`). Floating-point types are never used for ledger postings or payout arithmetic; payout multiplication (`floor(stake * multMilli / 1000)`) runs in `math/big.Int` with an `int64` overflow guard.

## Ledger Design (`internal/ledger/ledger.go`, `migrations/0001_init_ledger.sql`)

Every balance mutation must go through `ledger.Post` or `ledger.PostTx` as a `Posting` containing entries whose `amount_nano` values sum to exactly zero.

### Database-Enforced Invariants

1. **Zero-sum transactions**: A `DEFERRABLE INITIALLY DEFERRED` constraint trigger (`trg_assert_tx_balanced` on `ledger_entries`) verifies at `COMMIT` time that `SUM(amount_nano) = 0` for every `tx_id`. The application also checks this before inserting.
2. **Non-negative balances**: The `accounts` table enforces `CHECK (allow_negative OR balance_nano >= 0)`. Overdrafts raise PostgreSQL error `23514` (`check_violation`) atomically inside the transaction — no optimistic balance checks or TOCTOU races.
3. **Deadlock-free locking**: Before updating balances, `PostTx` sorts entries in ascending `AccountID` order so concurrent multi-account postings always acquire row locks in the same deterministic order.
4. **Idempotency**: `ledger_transactions.idempotency_key` has a `UNIQUE` index. When a caller provides an `IdempotencyKey` that already exists, `PostTx` returns the prior transaction ID without double-posting.

### Chart of Accounts

| Account Type | Scope | `allow_negative` | Purpose |
|---|---|---|---|
| `USER_BALANCE` | Per user (`owner_user_id = user.id`) | `false` | Spendable user TON balance. Created on demand via `EnsureUserBalance`. |
| `BET_ESCROW` | System singleton | `false` | Holds active user stakes locked in open prediction bets or in-flight games. |
| `LIABILITY_RESERVE` | System singleton | `false` | Holds the house's potential profit payout reserved at prediction bet placement. |
| `HOUSE_TREASURY` | System singleton | `true` *(since `0014`)* | House bankroll / net position. Started `false` in `0001`; migration `0014_treasury_allow_negative.sql` set `allow_negative = true` so players are never blocked by temporary float shortfalls while the operator tops up. |
| `FEE_REVENUE` | System singleton | `false` | Accumulated withdrawal network/service fees (`0.05 TON` per withdrawal). |
| `GIFT_INVENTORY` | System singleton | `false` | Reserved schema account for gift inventory accounting. |
| `EXTERNAL_TON` | System singleton | `true` | Contra-account representing native TON entering or leaving the platform (also used for `house_capital` seed and test-phase `signup_bonus`). |
| `EXTERNAL_STARS` | System singleton | `true` | Contra-account mirroring Telegram Stars inflows in TON-equivalent nano (added in `0004`) for Fragment cash-out reconciliation. |
| `EXTERNAL_GIFT` | System singleton | `true` | Reserved contra-account for external gift inflows. |

### Posting Matrix

| Operation | Ledger `kind` | Idempotency Key | Entries (`-` debit, `+` credit) |
|---|---|---|---|
| **Market bet place** | `bet_place` | *(none; row-locked)* | `USER_BALANCE -stake`, `BET_ESCROW +stake`, `HOUSE_TREASURY -profit`, `LIABILITY_RESERVE +profit` |
| **Market bet win** | `bet_settle` | `settle:<betID>` | `BET_ESCROW -stake`, `USER_BALANCE +stake`, `LIABILITY_RESERVE -profit`, `USER_BALANCE +profit` |
| **Market bet loss** | `bet_settle` | `settle:<betID>` | `BET_ESCROW -stake`, `HOUSE_TREASURY +stake`, `LIABILITY_RESERVE -profit`, `HOUSE_TREASURY +profit` |
| **Stars deposit** | `deposit_stars` | `stars:<chargeID>` | `EXTERNAL_STARS -nano`, `USER_BALANCE +nano` |
| **TON deposit** | `deposit_ton` | `ton:<txHash>` | `EXTERNAL_TON -amount`, `USER_BALANCE +amount` |
| **TON withdrawal** | `withdraw_ton` | *(none; balance CHECK)* | `USER_BALANCE -gross`, `EXTERNAL_TON +(gross - fee)`, `FEE_REVENUE +fee` |
| **Signup bonus** | `signup_bonus` | `signup_bonus:<userID>` | `EXTERNAL_TON -bonus`, `USER_BALANCE +bonus` |
| **Rocket bet / cashout / bust** | `rocket_place` / `rocket_cashout` / `rocket_bust` | `rocket_cashout:<id>` / `rocket_bust:<id>` | Place: `USER -s`, `ESCROW +s`; Cashout: `ESCROW -s`, `TREASURY -profit`, `USER +payout`; Bust: `ESCROW -s`, `TREASURY +s` |
| **Dice / Cases / Basket** | `*_place` + `*_win`/`*_lose`/`case_settle`/`*_miss` | `<game>_settle:<id>` | Atomic single DB tx: `USER -> ESCROW`, then `ESCROW -> USER` (+ `TREASURY` delta for profit or loss) |

---

## Scenario 1: Prediction Market Bet & Settlement

Placing a bet locks both the `outcomes` and `markets` rows (`FOR UPDATE OF o, m`) to verify `status = 'OPEN'`, enforce the **one active bet per market per user** rule, check per-outcome liability caps, and move both the user stake and house profit reserve atomically. Resolution settles all `PLACED` bets under `FOR UPDATE` locks with per-bet idempotency keys.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mini App
    participant API as HTTP API / betting
    participant DB as PostgreSQL (Ledger & Bets)
    participant Resolver as Polymarket Resolver
    participant Gamma as Polymarket Gamma API

    Note over Client,DB: Phase A — Place Bet
    Client->>API: POST /api/bets {outcome_id, stake_nano}
    API->>DB: BEGIN TX
    API->>DB: SELECT outcome + market FOR UPDATE OF o, m
    API->>DB: Check status='OPEN', close_time, no active PLACED bet for (user, market)
    API->>DB: Compute payout = floor(stake * odds_milli / 1000), profit = payout - stake
    API->>DB: ledger.PostTx("bet_place"):<br/>USER_BALANCE -stake, BET_ESCROW +stake,<br/>HOUSE_TREASURY -profit, LIABILITY_RESERVE +profit
    API->>DB: INSERT INTO bets (status='PLACED', ledger_tx_place)
    API->>DB: UPDATE outcomes total_stake_nano, total_payout_nano
    API->>DB: COMMIT (non-negative CHECK + zero-sum trigger)
    API-->>Client: 200 OK {bet}

    Note over Resolver,Gamma: Phase B — Automatic Resolution (every 300s)
    Resolver->>DB: SELECT DISTINCT markets with PLACED bets
    Resolver->>Gamma: GET /markets?condition_ids=...&closed=true
    Gamma-->>Resolver: Closed market with outcomePrices (winner >= 0.99)
    Resolver->>DB: BEGIN TX
    Resolver->>DB: SELECT status FROM markets WHERE id=$1 FOR UPDATE
    Resolver->>DB: SELECT bets WHERE market_id=$1 AND status='PLACED' FOR UPDATE
    loop For each PLACED bet
        alt bet.outcome_id == winningOutcomeID (WON)
            Resolver->>DB: ledger.PostTx("bet_settle", key="settle:<id>"):<br/>BET_ESCROW -stake, LIABILITY_RESERVE -profit,<br/>USER_BALANCE +(stake + profit)
            Resolver->>DB: UPDATE bets SET status='WON', ledger_tx_settle
        else Losing outcome (LOST)
            Resolver->>DB: ledger.PostTx("bet_settle", key="settle:<id>"):<br/>BET_ESCROW -stake, LIABILITY_RESERVE -profit,<br/>HOUSE_TREASURY +(stake + profit)
            Resolver->>DB: UPDATE bets SET status='LOST', ledger_tx_settle
        end
    end
    Resolver->>DB: UPDATE markets SET status='RESOLVED', resolved_outcome_id
    Resolver->>DB: COMMIT
```

---

## Scenario 2: Telegram Stars Deposit

Stars are valued in USD (`StarUSDWithdraw = $0.013` per star) with a spread/volatility cushion (`DepositBuffer = 0.90`) and converted to nano-TON using the live CoinGecko TON/USD price:

$$\text{nano} = \text{round}\left(\frac{\text{stars} \times 0.013 \times 0.90}{\text{tonUSD}} \times 10^9\right)$$

Two idempotency layers prevent double credits on webhook retries: the `UNIQUE` `star_deposits.telegram_payment_charge_id` constraint and the ledger idempotency key `stars:<chargeID>`.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mini App
    participant API as Go API (httpapi + deposits)
    participant TG as Telegram Bot API
    participant CG as CoinGecko API
    participant DB as PostgreSQL

    Client->>API: GET /api/deposit/stars/quote?stars=100
    API->>CG: Fetch live TON/USD (5m cache)
    CG-->>API: tonUSD
    API-->>Client: 200 OK {stars, ton_nano}

    Client->>API: POST /api/deposit/stars/invoice {stars: 100}
    API->>TG: createInvoiceLink (currency="XTR", payload="dep:<userID>")
    TG-->>API: invoice link
    API-->>Client: 200 OK {link}

    Client->>TG: Telegram.WebApp.openInvoice(link)
    TG->>API: POST /api/tg/webhook (pre_checkout_query)<br/>Header: X-Telegram-Bot-Api-Secret-Token
    API->>API: Constant-time secret check (fail-closed)
    API->>TG: answerPreCheckoutQuery(ok=true)
    API-->>TG: 200 OK

    TG->>API: POST /api/tg/webhook (message.successful_payment, XTR)<br/>Header: X-Telegram-Bot-Api-Secret-Token
    API->>CG: rates.TonUSD() (reject if stale > 30m)
    API->>DB: BEGIN TX
    API->>DB: Check star_deposits by telegram_payment_charge_id
    alt Not yet credited
        API->>DB: ledger.PostTx("deposit_stars", key="stars:<chargeID>"):<br/>EXTERNAL_STARS -nano, USER_BALANCE +nano
        API->>DB: INSERT INTO star_deposits (..., ton_usd_milli)
        API->>DB: COMMIT
    end
    API-->>TG: 200 OK (or 500 on transient error so Telegram retries)
    Client->>API: GET /api/me (refetch balance)
    API-->>Client: Updated balance_nano
```

---

## Scenario 3: Native TON Deposit

Users send native TON to one house deposit address using TON Connect, attaching a unique 8-character memo (from a 31-character look-alike-free alphabet, keyspace $31^8 \approx 8.5 \times 10^{11}$). The backend credits the **actual confirmed on-chain amount** 1:1, ignoring transfers below `0.1 TON` (`MinTonDepositNano`).

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mini App + TON Connect
    participant API as Go API
    participant Chain as TON Blockchain / Toncenter
    participant Watcher as TON Watcher (every 20s)
    participant DB as PostgreSQL

    Client->>API: GET /api/deposit/ton/address
    API->>DB: deposits.EnsureTonMemo(userID)<br/>(assign unique 8-char memo if NULL)
    DB-->>API: memo
    API-->>Client: 200 OK {address, memo, min_nano}

    Client->>Chain: User confirms TON transfer to house address with comment=memo

    loop Poll cycle (20s)
        Watcher->>Chain: GET toncenter/api/v2/getTransactions?address=...&limit=30
        Chain-->>Watcher: Recent confirmed transactions
        loop Each inbound internal tx (value >= 0.1 TON, non-empty comment)
            Watcher->>DB: SELECT id FROM users WHERE ton_deposit_memo = comment
            alt User found
                Watcher->>DB: BEGIN TX
                Watcher->>DB: SELECT id FROM ton_deposits WHERE tx_hash = $1
                alt Not yet credited
                    Watcher->>DB: ledger.PostTx("deposit_ton", key="ton:<txHash>"):<br/>EXTERNAL_TON -amount, USER_BALANCE +amount
                    Watcher->>DB: INSERT INTO ton_deposits (user_id, tx_hash, amount_nano, ledger_tx_id)
                    Watcher->>DB: COMMIT
                end
            end
        end
    end
```

---

## Scenario 4: On-Chain TON Withdrawal

Withdrawals debit the user's balance **atomically at request time** (minimum `1 TON`, withheld fee `0.05 TON`) and enqueue a `pending` row. The background sender claims rows with `FOR UPDATE SKIP LOCKED` to guarantee at-most-once broadcast. If `SendWaitTransaction` returns an error, the row is marked `'failed'` **without automatically reversing the ledger** — preventing a double-credit or double-payout if the transaction actually landed on-chain despite a network timeout.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Mini App
    participant API as Go API (httpapi + withdrawals)
    participant DB as PostgreSQL
    participant Sender as TON Sender Worker (every 15s)
    participant Chain as TON Mainnet Liteserver (V4R2)

    Client->>API: POST /api/withdraw {to_address, amount_nano}
    API->>API: Validate TON address (offline) & amount >= 1 TON
    API->>DB: BEGIN TX
    API->>DB: ledger.PostTx("withdraw_ton"):<br/>USER_BALANCE -amount_nano,<br/>EXTERNAL_TON +(amount_nano - 0.05 TON),<br/>FEE_REVENUE +0.05 TON
    Note over DB: Non-negative CHECK rejects overdrafts (23514 -> 400)
    API->>DB: INSERT INTO withdrawals (status='pending', ledger_tx_id)
    API->>DB: COMMIT
    API-->>Client: 200 OK {id, status:"pending", amount_nano, fee_nano, send_nano}

    loop ProcessPending cycle (15s, up to 20 rows)
        Sender->>DB: UPDATE withdrawals SET status='sending'<br/>WHERE id = (SELECT id ... WHERE status='pending'<br/>ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
        alt Claimed a row
            Sender->>Chain: Mutex lock -> BuildTransfer -> SendWaitTransaction(to, send_nano, "Withdrawal #<id>")
            alt Broadcast & confirmed
                Chain-->>Sender: tx_hash (hex)
                Sender->>DB: UPDATE withdrawals SET status='sent', tx_hash=$2, sent_at=now()
            else Send error
                Chain-->>Sender: error
                Sender->>DB: UPDATE withdrawals SET status='failed', error=$2
                Note over Sender,DB: Ledger is NOT auto-reversed (manual review avoids double payout)
            end
        end
    end
```
