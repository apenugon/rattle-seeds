# rate_limiter

Formally verified zero-allocation integer rate limiters: GCRA (Generic Cell Rate Algorithm), Token Bucket, and Sliding Window Counter — exact overflow-free arithmetic, no floating-point drift.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to its exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add rate_limiter
```

```toml
[dependencies]
rate_limiter = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

All arithmetic is integer-only with `MAX_SAFE = 1_000_000_000` bounds; overflow and backward-time edges are proven rejected by construction.

| Function | Proven property |
|---|---|
| `GcraLimiter::new(emission_interval, burst_capacity) -> Option<Self>` | equals `elim`: `None` iff any input is zero or exceeds `MAX_SAFE`; `Some` sets `TAT = 0`, `dvl = (burst-1) * interval` |
| `GcraLimiter::tat(&self) -> u64` | equals current internal TAT |
| `GcraLimiter::reset(&mut self)` | resets TAT to `0`, other fields preserved |
| `GcraLimiter::check_and_update(&mut self, now, cost) -> (bool, u64)` | equals `gcra_check_spec`: `(true, 0)` and TAT advanced iff `new_tat <= now + dvl + interval`; else `(false, retry_after)` with TAT unchanged |
| `TokenBucket::new(capacity, refill_per_tick, initial_tick) -> Option<Self>` | equals `elim`: `None` iff `capacity == 0` or over `MAX_SAFE`; `Some` starts full at `initial_tick` |
| `TokenBucket::available(&self) -> u64` | equals current internal token count |
| `TokenBucket::capacity(&self) -> u64` | equals configured capacity |
| `TokenBucket::refill(&mut self, now_tick)` | equals `tb_refill_tokens/tick_spec`: monotonic saturating refill to `capacity`, backward ticks ignored |
| `TokenBucket::try_acquire(&mut self, now_tick, cost) -> bool` | equals `tb_acquire_spec`: refills then consumes `cost` iff available |
| `sliding_window_allow(prev, curr, elapsed, window, limit) -> Option<bool>` | equals `sliding_window_allow_spec`: `None` iff `window == 0` or `elapsed > window`; else exact cross-multiplied weighted admission `prev*(window-elapsed) + (curr+1)*window <= limit*window` |

## Usage

```rust
use rate_limiter::{GcraLimiter, TokenBucket, sliding_window_allow};

// GCRA: 1 req per 100 ms, burst of 3 -> dvl = 200 ms
let mut g = GcraLimiter::new(100, 3).unwrap();
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1100
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1200
assert_eq!(g.check_and_update(1000, 1), (true, 0));   // tat = 1300 (limit = 1300)
assert_eq!(g.check_and_update(1000, 1), (false, 100)); // retry after 100 ms
assert_eq!(g.check_and_update(1100, 1), (true, 0));
g.reset();
assert_eq!(g.tat(), 0);

// Token Bucket: cap=10, refill=2/tick
let mut tb = TokenBucket::new(10, 2, 0).unwrap();
assert!(tb.try_acquire(0, 7));
assert_eq!(tb.available(), 3);
assert!(!tb.try_acquire(0, 5));
assert!(tb.try_acquire(2, 7));
assert_eq!(tb.available(), 0);
tb.refill(100);
assert_eq!(tb.available(), 10);

// Sliding Window Counter: window=100, limit=10, prev=8, curr=5, elapsed=50
assert_eq!(sliding_window_allow(8, 5, 50, 100, 10), Some(true));
assert_eq!(sliding_window_allow(8, 6, 50, 100, 10), Some(false));
assert_eq!(sliding_window_allow(8, 5, 101, 100, 10), None);
assert_eq!(sliding_window_allow(8, 5, 0, 0, 10), None);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```