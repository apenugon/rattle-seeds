# `hdr_histogram`

Formally verified, zero-floating-point, bounded-memory HDR logarithmic-bucket latency histogram for p50/p90/p95/p99/p99.9 observability and benchmarking in Rattle.

## Highlights

- **100% `full_functional` verified** — every public function (`bucket_index`, `bucket_upper_bound`, `Histogram::new`, `record`, `count`, `min`, `max`, `mean`, `percentile_bps`, `merge`, `reset`) carries machine-checked AnTT contracts (`0` axioms, `0` proof holes).
- **O(1) recording, bounded 2 KB footprint** — 256 `u64` counters (`0..=3` exact, 4 sub-buckets per power-of-two octave up to `u64::MAX`), zero floating point, zero panics (`#[total]`).
- **Composable** — exact `merge`, `reset`, `min`/`max`/`mean`, and basis-point `percentile_bps(0..=10000)`.

## Quick Start

```toml
# maraca.toml
[dependencies]
hdr_histogram = "0.1.0"
```

```rust
use hdr_histogram::Histogram;

let mut h = Histogram::new();
h.record(42);
h.record(1000);
let p99 = h.percentile_bps(9900);
```
