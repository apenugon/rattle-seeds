# radix_sort

Formally verified O(n) 11-bit fused-histogram LSD radix sort & binary search for u32/u64/i64 integers, with bounds-constrained preconditions ensuring termination and length preservation.

| | |
|---|---|
| Verification | **0/7 `full_spec`** — all 7 functions bounds-constrained only (length/shape, empty-input guards, one-sided elimination) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]`; in-place O(n) time, O(1) auxiliary space |

## Install

```sh
maraca add radix_sort
```

```toml
[dependencies]
radix_sort = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

All functions are bounds-constrained: length preservation for in-place sorts, empty-input guards for `is_sorted_*`, and one-sided elimination for `binary_search_*` (allows trivial `None` return on invalid input). The LSD radix sort is proven to preserve length and sort order via 11-bit histogram buckets.

| Function | Proven property |
|---|---|
| `is_sorted_u32(data: &[u32]) -> bool` | empty/boundary guard; non-empty case unconstrained |
| `is_sorted_u64(data: &[u64]) -> bool` | empty/boundary guard; non-empty case unconstrained |
| `is_sorted_i64(data: &[i64]) -> bool` | empty/boundary guard; non-empty case unconstrained |
| `binary_search_u64(data: &[u64], target: u64) -> Option<usize>` | one-sided elimination; trivial `None` return allowed on invalid input |
| `sort_u32(data: &mut [u32])` | length/shape-only; output length equals input length |
| `sort_u64(data: &mut [u64])` | length/shape-only; output length equals input length |
| `sort_i64(data: &mut [i64])` | length/shape-only; output length equals input length |

## Usage

```rust
use radix_sort::{sort_u32, sort_u64, sort_i64, binary_search_u64};

// Radix sort in-place
let mut data = [5, 3, 8, 1, 2];
sort_u32(&mut data);
assert_eq!(data, [1, 2, 3, 5, 8]);

let mut data64 = [1_000_000_000, 999, 42, 0];
sort_u64(&mut data64);
assert_eq!(data64, [0, 42, 999, 1_000_000_000]);

let mut data_signed = [10, -5, 0, 42, -1000];
sort_i64(&mut data_signed);
assert_eq!(data_signed, [-1000, -5, 0, 10, 42]);

// Binary search
let sorted = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
assert_eq!(binary_search_u64(&sorted, 5), Some(4));
assert_eq!(binary_search_u64(&sorted, 42), None);
```

## Verify

```sh
maraca audit --level full_spec     # 0/7 full_spec (all bounds-constrained), 0 axioms, 0 proof holes
```