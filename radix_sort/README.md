# radix_sort

Formally verified O(n) 11-bit fused-histogram LSD radix sort & binary search for `u32`, `u64`, and `i64` integers — proved to **100% mathematical spec compliance (`7/7 full_spec ★`)**: exact deterministic radix-sort spec, **mathematical sortedness**, **exact multiset permutation preservation (`Perm`)**, and **statically bounds-check-free** hot scatter loops.

| | |
|---|---|
| Verification | **7/7 `full_spec`** (`[policy] level = "full_spec"`) — 100% exact value-level specs |
| Mutation testing | **10/10 mutants killed (100.0%)** via `maraca audit --mutate` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]`; 3-pass `u32` / 6-pass `u64`/`i64` 11-bit fused-histogram LSD radix sort with proved-equivalent single-bucket pass skipping |

## Install

```sh
maraca add radix_sort
```

```toml
[dependencies]
radix_sort = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Every public function carries an exact AnTT functional specification with zero axioms and zero holes. All three sorts simultaneously prove exact spec equivalence, sortedness, and `Perm` (exact multiset preservation), and use the `IsBucketStarts` prefix-sum invariant to statically eliminate bounds checks inside the scatter inner loops.

| Function | Proven property |
|---|---|
| `is_sorted_u32(data: &[u32]) -> bool` | `result ≡ is_sorted_nat data.now` |
| `is_sorted_u64(data: &[u64]) -> bool` | `result ≡ is_sorted_nat data.now` |
| `is_sorted_i64(data: &[i64]) -> bool` | `result ≡ is_sorted_int data.now` |
| `binary_search_u64(data: &[u64], target: u64) -> Option<usize>` | `None → bsearch_spec data.now target ≡ none`; `Some idx → (bsearch_spec ≡ some idx) × (idx < length data.now) × (get_elem? data.now idx ≡ some target)` |
| `sort_u32(data: &mut [u32])` | `data.new ≡ sort_u32_spec data.old`, `is_sorted_nat data.new ≡ true`, `Perm data.old data.new`, `length data.new ≡ length data.old` |
| `sort_u64(data: &mut [u64])` | `data.new ≡ sort_u64_spec data.old`, `is_sorted_nat data.new ≡ true`, `Perm data.old data.new`, `length data.new ≡ length data.old` |
| `sort_i64(data: &mut [i64])` | `data.new ≡ sort_i64_spec data.old`, `is_sorted_int data.new ≡ true`, `Perm data.old data.new`, `length data.new ≡ length data.old` |

## Usage

```rust
use radix_sort::{is_sorted_u32, sort_u32, sort_u64, sort_i64, binary_search_u64};

let mut data: [u32; 5] = [5, 3, 8, 1, 2];
sort_u32(&mut data);
assert!(is_sorted_u32(&data));

let mut data64: [u64; 4] = [1_000_000_000, 999, 42, 0];
sort_u64(&mut data64);
assert_eq!(binary_search_u64(&data64, 42), Some(1));
assert_eq!(binary_search_u64(&data64, 7), None);

let mut data_signed: [i64; 5] = [10, -5, 0, 42, -1000];
sort_i64(&mut data_signed);
```

## Verify

```sh
maraca shake --brief               # 7/7 full_spec, 0 axioms, 0 holes, tests pass
maraca audit --mutate              # 10/10 mutants killed (100.0%)
```
