# rate_limit

Fast, formally verified, deterministic, zero-floating-point rate limiters: Token Bucket, GCRA (Generic Cell Rate Algorithm), and fixed-window Sliding Window Counter. Every public function proved equal to exact integer-arithmetic specs.

| | |
|---|---|
| Verification | **100% `full_spec`** — 8/8 functions proved against exact capacity, refill, and window specs |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add rate_limit
```

```toml
[dependencies]
rate_limit = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Exact token bucket capacity, millisecond refill with (elapsed_ms × tokens_per_sec) / 1000 integer arithmetic, GCRA theoretical arrival time (TAT) with burst tolerance, fixed-window exact rollover at window boundary.

| Function | Proven property |
|---|---|
| `TokenBucket::new(capacity, tokens_per_sec, initial_tokens)` | proves capacity, refill rate, initial tokens bounded and valid |
| `TokenBucket::try_acquire(tokens, now_ms) -> bool` | equals exact refill check: available += (elapsed_ms × tokens_per_sec)/1000, then available ≥ tokens |
| `TokenBucket::available() -> u32` | equals exact current token count (≤ capacity) |
| `GcraLimiter::new(emission_ms, burst_count)` | computes burst_tolerance_ms = emission_ms × burst_count |
| `GcraLimiter::check(now_ms) -> Result<u32, u32>` | equals exact GCRA spec: TAT update, retry-after = (allow_at + burst_tolerance) - now_ms |
| `FixedWindow::new(limit, window_ms, start_ms)` | proves limit and window bounded, start aligned |
| `FixedWindow::allow(now_ms) -> bool` | equals exact rollover check: if now_ms - start_ms ≥ window_ms, count = 0, start_ms = now_ms; then count < limit |
| `FixedWindow::count() -> u32` | equals exact count in current window |

## Usage

```rust
use rate_limit::{TokenBucket, GcraLimiter, FixedWindow};

// Token Bucket: 100 max tokens, refill 10/sec
let mut b = TokenBucket::new(100, 10, 1_000);
assert!(b.try_acquire(75, 1_000));
assert_eq!(b.available(), 25);
assert!(!b.try_acquire(30, 1_000)); // no time passed

// After 2.5s elapsed, refill 25 tokens (total 50)
assert!(b.try_acquire(50, 3_500));

// GCRA: 100ms emission interval, 2 burst count
let mut g = GcraLimiter::new(100, 2);
assert_eq!(g.burst_tolerance_ms, 200);
let remaining = g.check(0).unwrap(); // admitted, retry-after = 200ms

// Fixed window: 3 requests per 1000ms window
let mut w = FixedWindow::new(1000, 3, 0);
assert!(w.allow(0));
assert!(w.allow(500));
assert!(w.allow(999));
assert!(!w.allow(999)); // limit reached
assert_eq!(w.count, 3);

// Rollover after window
assert!(w.allow(1000)); // new window, count reset to 1
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```