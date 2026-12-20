# interval_tree

Formally verified half-open interval algebra `[start, end)`: O(1) point queries, linear-time canonical sorted interval coalescing, point-stabbing queries, and exact overlap-free total covered length. Ideal for OS VMAs, firewall ranges, and schedulers. All public functions `#[total]`, proved equal to the exact specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (12/12)** — every public function proved equal to its exact spec |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 1 test passed) |
| Proof mutation kill rate | **100%** (16/16 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; zero allocation in `total_covered_length`; all `#[total]` |

## Install

```sh
maraca add interval_tree
```

```toml
[dependencies]
interval_tree = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

`Interval` is a `Copy` half-open `[start, end)` pair of `u64`s; array functions take parallel `(starts, ends)` slices and reject length mismatch, unsorted input, or empty intervals with `None`.

| Function | Proven property |
|---|---|
| `Interval::new(start, end) -> Option<Interval>` | `None` iff `end < start`; else `Some` with exact `start`/`end` (`start ≤ end` allowed) |
| `Interval::len(&self) -> u64` | ≡ `iv_len_spec`: `end - start` (0 when empty) |
| `Interval::is_empty(&self) -> bool` | ≡ `iv_is_empty_spec`: `end <= start` |
| `Interval::contains_point(&self, x) -> bool` | ≡ `iv_contains_point_spec`: `start <= x < end` |
| `Interval::overlaps(&self, other) -> bool` | ≡ `iv_overlaps_spec`: `start < other.end && other.start < end` |
| `Interval::contains_interval(&self, other) -> bool` | ≡ `iv_contains_iv_spec`: `self.start <= other.start && other.end <= self.end` |
| `Interval::touches_or_overlaps(&self, other) -> bool` | ≡ `iv_touches_spec`: half-open touch-or-overlap predicate |
| `Interval::intersection(&self, other) -> Option<Interval>` | ≡ `iv_intersection_spec`: `Some([max starts, min ends))` iff overlapping |
| `Interval::hull(&self, other) -> Interval` | ≡ `iv_hull_spec`: `[min starts, max ends)` |
| `stab_point(starts, ends, x) -> Option<usize>` | ≡ `stab_point_spec`: first `i` with `starts[i] <= x < ends[i]` |
| `merge_sorted_intervals(starts, ends) -> Option<(Vec<u64>, Vec<u64>)>` | ≡ `merge_sorted_spec`: O(N) canonical strictly-disjoint, non-adjacent coalescing; `None` on unsorted/invalid input |
| `total_covered_length(starts, ends) -> Option<u64>` | ≡ `total_covered_spec`: exact union length without double-counting overlaps; saturating `u64` addition, zero heap allocation |

## Usage

```rust
use interval_tree::{merge_sorted_intervals, stab_point, total_covered_length, Interval};

let a = Interval::new(10, 20).unwrap();
let b = Interval::new(15, 30).unwrap();
assert_eq!(a.intersection(b), Some(Interval { start: 15, end: 20 }));
assert!(!b.overlaps(Interval::new(30, 40).unwrap()));

// Coalesce sorted intervals: [1,5), [3,8), [8,10), [15,20), [16,18) -> [1,10), [15,20)
let ss: [u64; 5] = [1, 3, 8, 15, 16];
let es: [u64; 5] = [5, 8, 10, 20, 18];
let (ms, me) = merge_sorted_intervals(&ss, &es).unwrap();
assert_eq!(ms, vec![1, 15]);
assert_eq!(me, vec![10, 20]);
assert_eq!(total_covered_length(&ss, &es), Some(14));
assert_eq!(stab_point(ms.as_slice(), me.as_slice(), 9), Some(0));
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (12/12), 0 axioms, 0 holes, 16/16 mutants killed
maraca verify           # VERIFIED ✔ — 1 test passed, 0 proof holes
```