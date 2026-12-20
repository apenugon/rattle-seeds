# `rate_limit`

Formally verified, deterministic, zero-allocation, zero-floating-point rate limiters for API servers, proxies, and DoS protection in Rattle.

## Highlights

- **100% `full_functional` verified** — every public method on `TokenBucket`, `GcraLimiter`, and `FixedWindow` carries machine-checked AnTT `requires`/`ensures` contracts (`0` axioms, `0` proof holes).
- **Zero floating point, zero heap allocation, zero panics (`#[total]`)** — pure `u64` saturating integer arithmetic with monotone millisecond clocks.
- **Three battle-tested algorithms:**
  - `TokenBucket`: bursty traffic shaper with proved capacity bound (`tokens <= capacity`) and monotone clock.
  - `GcraLimiter`: Generic Cell Rate Algorithm returning `Ok(remaining_burst_ms)` or `Err(retry_after_ms)` with proved TAT monotonicity.
  - `FixedWindow`: fixed-window request counter with proved hard cap (`count <= limit`).

## Quick Start

```toml
# maraca.toml
[dependencies]
rate_limit = "0.1.0"
```

```rust
use rate_limit::{FixedWindow, GcraLimiter, TokenBucket};

let mut tb = TokenBucket::new(100, 10, 0);
assert!(tb.try_acquire(25, 0));

let mut gcra = GcraLimiter::new(100, 5);
assert!(gcra.check(0).is_ok());

let mut fw = FixedWindow::new(1000, 60, 0);
assert!(fw.allow(50));
```
