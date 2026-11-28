# Provably Fair Games

All four instant games in Predict Market (**Rocket**, **Dice**, **Cases**, and **Basketball**) use cryptographic **commit–reveal** randomness built on `crypto/rand`, `SHA-256`, and `HMAC-SHA256`. Every outcome is derived deterministically using integer arithmetic (no floating-point randomness), so any player can independently reproduce and verify every past result once the server seed is revealed.

> Prediction market bets do not use server seeds — they settle automatically from public Polymarket resolution results (`internal/polymarket/resolver.go`).

## Commit–Reveal Flow

Predict Market uses two commit–reveal patterns depending on whether the game is shared or single-player:

- **Shared rounds (Rocket)**: One 32-byte `server_seed` per round. Its SHA-256 hash (`server_seed_hash`) is published during `BETTING`, and the raw `server_seed` is revealed automatically as soon as the round transitions to `CRASHED`.
- **Single-player streams (Dice, Cases, Basketball)**: One 32-byte `server_seed` and an 8-byte hex `client_seed` per user, with a monotonically incrementing `nonce` (starting at `1` on the first play). Calling `/api/<game>/rotate` reveals the old `server_seed`, commits a new `server_seed_hash`, optionally updates `client_seed`, and resets `nonce = 0`.

```mermaid
sequenceDiagram
    autonumber
    participant Player as Player (Mini App)
    participant API as Go API / Game Engine
    participant DB as PostgreSQL

    Note over Player,DB: Pattern A — Rocket (Per-Round Commit & Auto-Reveal)
    API->>API: Generate 32-byte server_seed<br/>seed_hash = SHA256(server_seed)
    API->>DB: INSERT rocket_rounds (server_seed_hash, status='BETTING')
    API->>API: crash_milli = CrashMilli(server_seed, round_id, edgeBp, maxMilli)
    API-->>Player: SSE BETTING frame {round_id, seed_hash}
    Player->>API: POST /api/rocket/bet {stake_nano}
    API-->>Player: SSE FLYING frames (crash_milli & seed stay hidden)
    API->>DB: UPDATE rocket_rounds SET status='CRASHED', server_seed=$2
    API-->>Player: SSE CRASHED frame {crash_milli, seed, seed_hash}
    Player->>Player: Verify SHA256(seed) == seed_hash<br/>and recompute CrashMilli(seed, round_id)

    Note over Player,DB: Pattern B — Dice / Cases / Basketball (Per-User Seed + Nonce)
    Player->>API: GET /api/dice/state
    API->>DB: Ensure dice_seeds row (server_seed, SHA256 hash, client_seed, nonce=0)
    API-->>Player: {server_seed_hash, client_seed, nonce}
    loop Each instant play (n = 1, 2, ...)
        Player->>API: POST /api/dice/roll {bet_kind, bet_target, stake_nano}
        API->>DB: UPDATE dice_seeds SET nonce = nonce + 1 RETURNING server_seed, client_seed, nonce
        API->>API: HMAC-SHA256(server_seed, "{client_seed}:{nonce}") -> outcome
        API-->>Player: {nonce, die1, die2, sum, won, payout_nano, server_seed_hash}
    end
    Player->>API: POST /api/dice/rotate {client_seed: "my-new-seed"}
    API->>DB: Lock dice_seeds FOR UPDATE -> swap seed, reset nonce=0
    API-->>Player: {old_server_seed, old_server_hash, rolled_nonce, server_seed_hash, client_seed}
    Player->>Player: Verify SHA256(old_server_seed) == old_server_hash<br/>and replay nonces 1..rolled_nonce
```

---

## 1. Rocket (`internal/rocket/fair.go`)

Each round generates 32 random bytes (`GenerateSeed`), commits `hex(SHA-256(seed))` in `rocket_rounds.server_seed_hash`, and derives the crash point `CrashMilli(seed, roundID, edgeBp, maxMilli)` from `seed` and the big-endian 64-bit `round_id`:

1. Compute the 32-byte MAC:
   $$\text{mac} = \text{HMAC-SHA256}\big(\text{key} = \text{seed},\; \text{msg} = \text{uint64\_be}(\text{roundID})\big)$$
2. Take the first **52 bits** of `mac` as an integer $h \in [0, 2^{52})$:
   - Read the first 7 bytes (`sum[:7]`, 56 bits) as a big-endian integer and right-shift by 4 bits (`h >> 4`).
3. Map $h$ to a milli-multiplier ($\times 1000$) using exact `math/big.Int` integer division:
   $$m = \left\lfloor \frac{(10000 - \text{edgeBp}) \cdot 2^{52}}{10 \cdot (2^{52} - h)} \right\rfloor$$
4. Clamp $m$ to $[1000,\; \text{maxMilli}]$ (defaults in `rocket.DefaultConfig()`: `edgeBp = 500` = 5% house edge, `maxMilli = 50000` = `50.00×`). Any result below `1000` lands as an instant `1.00×` bust, which realizes the house edge uniformly across every cashout target.

---

## 2. Dice (`internal/dice/fair.go`)

Each player has a row in `dice_seeds` storing a secret 32-byte `server_seed`, its `server_seed_hash`, a public `client_seed` (defaults to 8 random bytes in hex, 16 hex chars), and `nonce` (starts at `0`).

On every roll (`POST /api/dice/roll`), the database atomically executes:

```sql
UPDATE dice_seeds SET nonce = nonce + 1 WHERE user_id = $1
RETURNING server_seed, client_seed, nonce
```

Because `UPDATE` acquires a row-level lock on `dice_seeds`, concurrent requests from the same user are strictly serialized and can never reuse a nonce.

1. Compute the 32-byte MAC:
   $$\text{mac} = \text{HMAC-SHA256}\big(\text{key} = \text{server\_seed},\; \text{msg} = \text{"\{client\_seed\}:\{nonce\}"}\big)$$
2. Split `mac` into two 16-byte halves: `mac[0:16]` for **Die 1**, `mac[16:32]` for **Die 2**.
3. Map each 16-byte slice to a uniform value in $\{1, 2, 3, 4, 5, 6\}$ using **rejection sampling** (`die()`):
   - Scan bytes left-to-right; take the first byte $x < 252$ (since $252 = 6 \times 42$ is the largest multiple of 6 $\le 256$, skipping `252..255` eliminates modulo bias completely).
   - Return $(x \bmod 6) + 1$.
   - *(Fallback returns `1` if all 16 bytes are $\ge 252$, probability $(4/256)^{16} \approx 5.4 \times 10^{-30}$.)*
4. Check win condition and payout multiplier (`MultMilli`):
   - `low` (sum `2..6`): 15 ways of 36
   - `high` (sum `8..12`): 15 ways of 36
   - `exact` (sum `2..12`): $6 - |\text{target} - 7|$ ways of 36 (e.g., 6 ways for `7`, 1 way for `2` or `12`)
   - $\text{MultMilli} = \lfloor (10000 - \text{edgeBp}) \times 36 / (10 \times \text{ways}) \rfloor$ (default `edgeBp = 1200` = 12% house edge → `2.112×` for low/high, `5.280×` for exact 7, `31.680×` for exact 2 or 12).

---

## 3. Cases & Basketball (`internal/casegame/fair.go`, `internal/basket/fair.go`)

Both single-player games follow the exact same per-user `server_seed` / `client_seed` / incrementing `nonce` / `/rotate` lifecycle as Dice, deriving a 32-byte `HMAC-SHA256(server_seed, "{client_seed}:{nonce}")` and reducing its first 8 bytes (`uint64_be(mac[:8])`) modulo `TotalWeight`:

- **Cases (`case_seeds`, `case_spins`)**: `TotalWeight = 100,000`, 6 rarity tiers (`grey 0×` = 67,382; `blue 2×` = 25,000; `purple 3×` = 6,000; `pink 7×` = 1,200; `red 25×` = 400; `gold 200×` = 18) → exact **90.0% RTP** (10% house edge).
- **Basketball (`basket_seeds`, `basket_throws`)**: `TotalWeight = 30,000`, 5 weighted landings (3 equal misses at 5,000 each = 50% miss; regular score `1.5×` = 13,200 = 44%; clean swish `4×` = 1,800 = 6%) → **50% hit chance**, exact **90.0% RTP** (10% house edge).

---

## How to Verify a Result Yourself

### Worked Examples

| Game | Inputs | Commitment (`SHA-256(seed)`) | Derived Output |
|---|---|---|---|
| **Rocket** | `seed` = `0123456789abcdef...` (32 bytes)<br/>`round_id` = `42`, `edgeBp` = `500`, `maxMilli` = `50000` | `4884fdaafea47c29fea7159d0daddd9c085d6200e1359e85bb81736af6b7c837` | `h` = `3035662228133248`<br/>`crash_milli` = **`2914`** (**`2.91×`**) |
| **Dice** | `seed` = `fedcba9876543210...` (32 bytes)<br/>`client_seed` = `"a1b2c3d4e5f60718"`, `nonce` = `1` | `8d2e4d6374b604562a5d8c04a4dfc035fa499ec7ad373bd48bd2bd62ca75c3b5` | `mac[0]=132` → `die1 = 1`<br/>`mac[16]=160` → `die2 = 5`<br/>`sum` = **`6`** |

### Standalone Verification Script (Node.js)

Run this script locally with any revealed hex `server_seed` to verify Rocket or Dice outcomes against the published `server_seed_hash`:

```javascript
const crypto = require("crypto");

function verifyRocket(seedHex, expectedHash, roundId, edgeBp = 500n, maxMilli = 50000n) {
  const seed = Buffer.from(seedHex, "hex");
  const hash = crypto.createHash("sha256").update(seed).digest("hex");
  if (hash !== expectedHash) throw new Error(`Seed hash mismatch: ${hash}`);

  const idBuf = Buffer.alloc(8);
  idBuf.writeBigUInt64BE(BigInt(roundId));
  const mac = crypto.createHmac("sha256", seed).update(idBuf).digest();

  const h = BigInt("0x" + mac.subarray(0, 7).toString("hex")) >> 4n;
  const scale = 1n << 52n;
  let m = ((10000n - edgeBp) * scale) / (10n * (scale - h));
  if (m < 1000n) m = 1000n;
  if (maxMilli > 0n && m > maxMilli) m = maxMilli;
  return Number(m); // milli-multiplier (e.g. 2914 = 2.914x)
}

function verifyDice(seedHex, expectedHash, clientSeed, nonce) {
  const seed = Buffer.from(seedHex, "hex");
  const hash = crypto.createHash("sha256").update(seed).digest("hex");
  if (hash !== expectedHash) throw new Error(`Seed hash mismatch: ${hash}`);

  const mac = crypto.createHmac("sha256", seed).update(`${clientSeed}:${nonce}`).digest();
  const drawDie = (buf) => {
    for (const x of buf) if (x < 252) return (x % 6) + 1;
    return 1;
  };
  const die1 = drawDie(mac.subarray(0, 16));
  const die2 = drawDie(mac.subarray(16, 32));
  return { die1, die2, sum: die1 + die2 };
}

console.log(
  "Rocket:",
  verifyRocket(
    "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    "4884fdaafea47c29fea7159d0daddd9c085d6200e1359e85bb81736af6b7c837",
    42
  )
); // -> 2914 (2.914x)

console.log(
  "Dice:",
  verifyDice(
    "fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210",
    "8d2e4d6374b604562a5d8c04a4dfc035fa499ec7ad373bd48bd2bd62ca75c3b5",
    "a1b2c3d4e5f60718",
    1
  )
); // -> { die1: 1, die2: 5, sum: 6 }
```
