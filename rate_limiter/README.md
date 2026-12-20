# rate_limiter

**100% mathematically spec-verified** (`10/10 full_spec`, `0` axioms, `0` holes, `11/11` proof-level mutants killed = `100.0%`) zero-allocation integer rate limiters — GCRA (Generic Cell Rate Algorithm), Token Bucket, and Sliding Window Counter — with exact overflow-free arithmetic and no floating-point drift.

## Highlights

- **Exact Integer-Only Specs:** every limiter is proved against value-level AnTT specs in `specs/Lib.antt` (`gcra_check_spec`, `tb_refill_tokens`/`tb_refill_tick`, `tb_acquire_spec`, `sliding_window_allow_spec`) bounded by `MAX_SAFE`; backward-time ticks and zero-cost/zero-capacity edges are proved rejected or ignored by construction.
- **GCRA with Exact TAT & Retry-After:** `check_and_update` returns the exact new Theoretical Arrival Time and the precise `retry_after` interval when rate-limited — no drift, no allocation.
- **Total & Copy-Only:** every method is `#[total]` on `Copy` structs; zero `unsafe`, zero heap allocation, ideal for API gateways and DoS protection.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
rate_limiter = "0.1.0"
```

```rust
use rate_limiter::{GcraLimiter, TokenBucket, sliding_window_allow};

// GCRA: 1 req per 100 ms, burst of 3 -> dvl = 200 ms
let mut g = GcraLimiter::new(100, 3).unwrap();
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1100
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1200
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1300 (limit)
assert_eq!(g.check_and_update(1000, 1), (false, 100)); // retry after 100 ms
assert_eq!(g.check_and_update(1100, 1), (true, 0));

// Token Bucket: cap=10, refill=2/tick
let mut tb = TokenBucket::new(10, 2, 0).unwrap();
assert!(tb.try_acquire(0, 7));
assert!(!tb.try_acquire(0, 5));
assert!(tb.try_acquire(2, 7));
assert_eq!(tb.available(), 0);
tb.refill(100);
assert_eq!(tb.available(), 10);

// Sliding Window Counter: window=100, limit=10, prev=8, curr=5, elapsed=50
assert_eq!(sliding_window_allow(8, 5, 50, 100, 10), Some(true));
assert_eq!(sliding_window_allow(8, 6, 50, 100, 10), Some(false));
assert_eq!(sliding_window_allow(8, 5, 101, 100, 10), None);
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `GcraLimiter::new(emission_interval, burst_capacity) -> Option<Self>` | `None` iff any input is `0` or `> MAX_SAFE`; else TAT = 0, `dvl = (burst-1) * interval` |
| `GcraLimiter::tat(&self) -> u64` | equals internal TAT |
| `GcraLimiter::reset(&mut self)` | TAT → 0, other fields preserved |
| `GcraLimiter::check_and_update(&mut self, now, cost) -> (bool, u64)` | equals `gcra_check_spec`: `(true, 0)` with TAT advanced iff `new_tat <= now + dvl + interval`; else `(false, retry_after)`, TAT unchanged |
| `TokenBucket::new(capacity, refill_per_tick, initial_tick) -> Option<Self>` | `None` iff `capacity == 0` or over `MAX_SAFE`; else starts full at `initial_tick` |
| `TokenBucket::available(&self) -> u64` / `capacity(&self) -> u64` | exact internal token count / configured capacity |
| `TokenBucket::refill(&mut self, now_tick)` | equals `tb_refill_tokens`/`tb_refill_tick`: monotonic saturating refill, backward ticks ignored |
| `TokenBucket::try_acquire(&mut self, now_tick, cost) -> bool` | equals `tb_acquire_spec`: refill then consume `cost` iff available |
| `sliding_window_allow(prev, curr, elapsed, window, limit) -> Option<bool>` | `None` iff `window == 0` or `elapsed > window`; else exact cross-multiplied admission `prev*(window-elapsed) + (curr+1)*window <= limit*window` |

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`10/10` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `11/11` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## License

Apache-2.0 — see the workspace [LICENSE](../LICENSE).