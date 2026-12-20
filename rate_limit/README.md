# rate_limit

Fast, formally verified, deterministic, zero-floating-point rate limiters: Token Bucket, GCRA (Generic Cell Rate Algorithm), and Fixed-Window Sliding Window Counter — every public function proved equal to exact integer-arithmetic specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — all three limiter state machines proved against exact capacity, refill, and window specs |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (7/7, `maraca audit --mutate`) |
| Tests passed | **3** (`maraca verify`) |
| Runtime | zero `unsafe`, zero floating-point |

## Install

```sh
maraca add rate_limit
```

```toml
[dependencies]
rate_limit = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Exact token-bucket capacity, millisecond refill with `(elapsed_ms / 1000 × rate) + ((elapsed_ms % 1000 × rate) / 1000)` saturating `u64` integer arithmetic, GCRA theoretical arrival time (TAT) with burst tolerance and exact retry-after, and fixed-window exact rollover at window boundary.

| Function | Proven property |
|---|---|
| `TokenBucket::new(capacity, refill_per_sec, now_ms)` | bucket filled to `capacity` at `now_ms`; capacity, rate, tokens exact |
| `TokenBucket::refill(&mut self, now_ms)` | equals `tb_refilled_tokens`: saturating `(elapsed_ms/1000 × rate) + ((elapsed_ms%1000 × rate)/1000)`, capped at capacity; backwards clock is a no-op |
| `TokenBucket::try_acquire(&mut self, cost, now_ms) -> bool` | equals exact refill check: refill to `now_ms`, then `tokens ≥ cost` ⇒ admit and deduct |
| `TokenBucket::available(&self) -> u64` | equals exact current token count (≤ capacity) |
| `GcraLimiter::new(emission_interval_ms, burst_count)` | proves `burst_tolerance_ms = burst_count × emission_interval_ms` |
| `GcraLimiter::check(&mut self, now_ms) -> Result<u64, u64>` | equals exact GCRA spec: `Ok(remaining_burst)` with TAT advance on admit, `Err(retry_after_ms)` when `allow_at > now_ms` |
| `FixedWindow::new(window_ms, limit, now_ms)` | fresh window at `now_ms` (`requires 1 ≤ window_ms`) |
| `FixedWindow::allow(&mut self, now_ms) -> bool` | equals exact rollover check: if `now_ms - window_start_ms ≥ window_ms`, reset `count = 0`, `window_start_ms = now_ms`; then admit iff `count < limit` |

## Usage

```rust
use rate_limit::{TokenBucket, GcraLimiter, FixedWindow};

// Token Bucket: 100 max tokens, refill 10/sec (from unit test)
let mut b = TokenBucket::new(100, 10, 1_000);
assert!(b.try_acquire(75, 1_000));
assert_eq!(b.available(), 25);
assert!(!b.try_acquire(30, 1_000)); // no time passed

// After 2.5s elapsed at 10 tokens/sec => +25 tokens => 50 available
b.refill(3_500);
assert_eq!(b.available(), 50);

// GCRA: 100ms emission interval, burst of 2 => 200ms burst tolerance
let mut g = GcraLimiter::new(100, 2);
assert_eq!(g.check(0), Ok(100));  // admitted, 100ms remaining burst
assert_eq!(g.check(0), Ok(0));    // admitted, burst exhausted
assert_eq!(g.check(0), Err(100)); // rejected, retry after exactly 100ms

// Fixed Window: 3 requests per 1000ms window
let mut w = FixedWindow::new(1000, 3, 0);
assert!(w.allow(0));
assert!(w.allow(999));
assert!(!w.allow(999));  // limit hit
assert!(w.allow(1000));  // exact rollover resets count
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (7/7)
maraca audit                       # 100% full_spec (8/8), 0 axioms, 0 proof holes
```