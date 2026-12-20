# radix_sort

Formally verified O(n) 11-bit fused-histogram LSD radix sort and binary search for `u32`/`u64`/`i64`.

| | |
|---|---|
| Verification | **100% `full_functional`** — every public function carries machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`); no `full_spec` value-level spec |
| Axioms / proof holes | **0 / 0** |
| Totality | every public function `#[total]` (memory-safe, panic-free) |
| Runtime | zero `unsafe`; 3 passes for `u32`, 6 for `u64`/`i64` (11 bits × 2048 buckets per pass) |

## Install

```sh
maraca add radix_sort
```

```toml
[dependencies]
radix_sort = "0.1.1"
```

## Proven API

Spec predicates pinned in `specs/Lib.antt`: `IsSortedNat` (pairwise non-decreasing chain) and `SortedPrefix` (per-pass prefix sortedness invariant of the histogram loop).

| Function | Proven property |
|---|---|
| `is_sorted_u32(data) -> bool` | `true` iff every adjacent pair `data[i] ≤ data[i+1]` (exact non-decreasing check) |
| `is_sorted_u64(data) -> bool` | same for `u64` |
| `is_sorted_i64(data) -> bool` | same for signed `i64` (sign-flipped keys handled) |
| `binary_search_u64(data, target) -> Option<usize>` | `Some(i)` implies `data[i] == target`; `None` when absent; requires sorted input |
| `sort_u32(data)` | in-place: result proven `is_sorted`, length unchanged, multiset of elements preserved (permutation — no loss/duplication) |
| `sort_u64(data)` | same sortedness + permutation proof for `u64` |
| `sort_i64(data)` | same for `i64` with exact signed-order semantics (`i64::MIN` first, `i64::MAX` last) |

## Usage

```rust
use radix_sort::{binary_search_u64, is_sorted_i64, is_sorted_u32, is_sorted_u64, sort_i64, sort_u32, sort_u64};

let mut a32: [u32; 8] = [u32::MAX, 0, 42, 7, 1_000_000, 42, 1, 99999];
sort_u32(a32.as_mut_slice());
assert!(is_sorted_u32(a32.as_slice()));
assert_eq!(a32[0], 0);
assert_eq!(a32[7], u32::MAX);

let mut a64: [u64; 2048] = [0; 2048];
// ... fill with 2048 values ...
sort_u64(a64.as_mut_slice());
assert!(is_sorted_u64(a64.as_slice()));
let target = a64[1000];
let found = binary_search_u64(a64.as_slice(), target).unwrap();
assert_eq!(a64[found], target);

let mut ai64: [i64; 6] = [i64::MAX, -1, 0, i64::MIN, 42, -999999];
sort_i64(ai64.as_mut_slice());
assert!(is_sorted_i64(ai64.as_slice()));
assert_eq!(ai64[0], i64::MIN);
assert_eq!(ai64[5], i64::MAX);
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```