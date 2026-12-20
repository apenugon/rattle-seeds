# interval_tree

Formally verified half-open interval algebra `[start, end)`: linear-time O(N) canonical sorted interval coalescing, point-stabbing queries, and exact overlap-free union length. Ideal for OS VMAs, firewall ranges, and schedulers. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add interval_tree
```

```toml
[dependencies]
interval_tree = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Half-open intervals `[start, end)` with `u64` arithmetic; merge/covered-length reject unsorted or empty input; total covered length saturates at `u64::MAX`.

| Function | Proven property |
|---|---|
| `Interval::new(start, end) -> Option<Interval>` | `None` iff `end < start`; else `Some` with exact `start`/`end` |
| `Interval::len() -> u64` | equals `iv_len_spec`: `end - start` (clamped at 0) |
| `Interval::is_empty() -> bool` | equals `iv_is_empty_spec`: `end <= start` |
| `Interval::contains_point(x) -> bool` | equals `iv_contains_point_spec`: `start <= x < end` |
| `Interval::overlaps(other) -> bool` | equals `iv_overlaps_spec`: both non-empty and share a point |
| `Interval::contains_interval(other) -> bool` | equals `iv_contains_iv_spec`: `other` fully inside `self` |
| `Interval::touches_or_overlaps(other) -> bool` | equals `iv_touches_spec`: overlap or touch (`a.end == b.start`) |
| `Interval::intersection(other) -> Option<Interval>` | equals `iv_intersection_spec`: `[max(s1,s2), min(e1,e2))` or `None` |
| `Interval::hull(other) -> Interval` | equals `iv_hull_spec`: `[min(s1,s2), max(e1,e2))` |
| `stab_point(starts, ends, x) -> Option<usize>` | equals `stab_point_spec`: first interval with `starts[i] <= x < ends[i]` |
| `merge_sorted_intervals(starts, ends) -> Option<(Vec, Vec)>` | equals `merge_sorted_spec`: O(N) coalescing; rejects unsorted/empty input |
| `total_covered_length(starts, ends) -> Option<u64>` | equals `total_covered_spec`: exact union length, no double-count, saturating |

## Usage

```rust
use interval_tree::{Interval, stab_point, merge_sorted_intervals, total_covered_length};

let a = Interval::new(10, 20).unwrap();
let b = Interval::new(15, 30).unwrap();
let c = Interval::new(30, 40).unwrap();

assert_eq!(Interval::new(20, 10), None);
assert!(a.overlaps(b));
assert_eq!(a.intersection(b), Some(Interval { start: 15, end: 20 }));
assert_eq!(a.hull(c), Interval { start: 10, end: 40 });

// Coalesce sorted intervals: [1,5), [3,8), [8,10), [15,20), [16,18) -> [1,10), [15,20)
let ss: [u64; 5] = [1, 3, 8, 15, 16];
let es: [u64; 5] = [5, 8, 10, 20, 18];
let (ms, me) = merge_sorted_intervals(&ss, &es).unwrap();
assert_eq!(ms, vec![1, 15]);
assert_eq!(me, vec![10, 20]);
assert_eq!(total_covered_length(&ss, &es), Some(14));

assert_eq!(stab_point(ms.as_slice(), me.as_slice(), 9), Some(0));
assert_eq!(stab_point(ms.as_slice(), me.as_slice(), 10), None);

// Unsorted input rejected
assert_eq!(merge_sorted_intervals(&[10, 5], &[20, 15]), None);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```