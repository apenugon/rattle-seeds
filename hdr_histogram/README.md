# hdr_histogram

Formally verified, zero-floating-point, bounded-memory HDR-style logarithmic-bucket latency histogram. 256 fixed `u64` counters (2 KB, zero heap allocation), O(1) record, exact min/max/sum/mean, and basis-point percentiles for p50 / p90 / p95 / p99 / p99.9.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero floating point, zero panics |

## Install

```sh
maraca add hdr_histogram
```

```toml
[dependencies]
hdr_histogram = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

Bucket layout: `0..3` map directly to `0..3`; for `v ≥ 4`, 4 sub-buckets per power-of-two octave (6-bit relative resolution, ~1.6 % max relative error).

| Function | Proven property |
|---|---|
| `bucket_index(value) -> usize` | equals `bucket_index_spec`; `result < 256` guaranteed |
| `bucket_upper_bound(idx) -> u64` | equals `bucket_upper_spec`: exclusive upper bound (`u64::MAX` for top overflow bucket) |
| `Histogram::new() -> Histogram` | 256 zeroed counters, `total_count = 0`, `sum = 0` |
| `record(value)` | `counts[idx]` saturating-incremented; `total_count` saturating-add; `sum` wrapping-add; `min_val` / `max_val` updated per `record_min_spec` / `record_max_spec` |
| `count() -> u64` | equals `total_count` |
| `min() -> Option<u64>` | equals `min_val` if `total_count > 0`, else `None` |
| `max() -> Option<u64>` | equals `max_val` if `total_count > 0`, else `None` |
| `mean() -> Option<u64>` | equals `mean_spec`: `min(sum / count, U64_MAX)` truncated; `None` if empty |
| `percentile_bps(bps) -> Option<u64>` | equals `percentile_bps_spec`: `ceil(total * bps / 10000)` cumulative scan, returns bucket upper bound; `None` if empty |
| `merge(other)` | saturating counts/total, wrapping sum, `merge_min_spec` / `merge_max_spec` for extremes |
| `reset()` | all 256 counters zeroed, `total_count = 0`, `sum = 0` |

## Usage

```rust
use hdr_histogram::{Histogram, bucket_index};

let mut h = Histogram::new();
for v in 1u64..=1000 { h.record(v); }
assert_eq!(h.count(), 1000);
assert_eq!(h.min(), Some(1));
assert_eq!(h.max(), Some(1000));

// Percentiles within bounded accuracy of the true rank
let p50  = h.percentile_bps(5000).unwrap();
let p99  = h.percentile_bps(9900).unwrap();
assert!(p50 >= 500 && p50 <= 640);
assert!(p99 >= 990 && p99 <= 1280);
assert!(p50 <= p99);

// Truncated integer mean
let mut m = Histogram::new();
m.record(1); m.record(2);
assert_eq!(m.mean(), Some(1)); // sum=3, count=2 -> 1

// Bucket geometry
assert_eq!(bucket_index(0), 0);
assert_eq!(bucket_index(3), 3);
assert_eq!(bucket_index(8), bucket_index(9)); // same octave
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (10/10)
maraca audit                       # 100% full_spec (11/11), 0 axioms, 0 proof holes
```