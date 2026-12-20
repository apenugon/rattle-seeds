# btree_map

Formally verified cache-friendly ordered `u64 -> u64` map with O(log N) binary-search `get` / `lower_bound` / `upper_bound` / `range_count`, O(1) `min_entry` / `max_entry`, and sorted-preserving `insert` / `remove`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public method proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero recursion |

## Install

```sh
maraca add btree_map
```

```toml
[dependencies]
btree_map = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Backed by parallel sorted `keys` / `vals` arrays. Strictly ascending (`xs[i] < xs[i+1]`, no duplicates). Binary search uses bounded fuel = `length xs` iterations.

| Function | Proven property |
|---|---|
| `new() -> BTreeMap` | empty: `keys ≡ []` and `vals ≡ []` |
| `len() -> usize` | equals `length keys` |
| `is_empty() -> bool` | equals `length keys == 0` |
| `is_sorted() -> bool` | equals `is_sorted_spec`: strictly ascending check over current keys |
| `lower_bound(key) -> usize` | equals `lower_bound_spec`: first index with `keys[i] >= key` |
| `upper_bound(key) -> usize` | equals `upper_bound_spec`: first index with `keys[i] > key` |
| `get(key) -> Option<u64>` | equals `get_spec`: `Some(vals[i])` iff `i < len && keys[i] == key`, else `None` |
| `contains_key(key) -> bool` | equals `contains_spec`: `get` is `Some` |
| `min_entry() -> Option<(u64,u64)>` | equals `min_entry_spec`: `(keys[0], vals[0])` if non-empty, else `None` |
| `max_entry() -> Option<(u64,u64)>` | equals `max_entry_spec`: `(keys[n-1], vals[n-1])` if non-empty, else `None` |
| `range_count(lo, hi_excl) -> usize` | equals `range_count_spec`: `upper_bound(hi) - lower_bound(lo)` (zero if `hi<=lo`) |
| `insert(key, val) -> Option<u64>` | equals `insert_spec`: `Some(old)` on update; `None` on fresh insert; sorted order preserved |
| `remove(key) -> Option<u64>` | equals `remove_spec`: `Some(old)` on removal; `None` if absent; sorted order preserved |

## Usage

```rust
use btree_map::BTreeMap;

let mut m = BTreeMap::new();
assert!(m.is_empty() && m.is_sorted());
assert_eq!(m.min_entry(), None);

for k in [30u64, 10, 50, 20, 40] { m.insert(k, k * 10); }
assert!(m.is_sorted());
assert_eq!(m.min_entry(), Some((10, 100)));
assert_eq!(m.max_entry(), Some((50, 500)));

assert_eq!(m.lower_bound(25), 2);            // first key >= 25 is 30
assert_eq!(m.upper_bound(30), 3);            // first key > 30 is 40
assert_eq!(m.range_count(15, 45), 3);        // 20, 30, 40
assert_eq!(m.get(30), Some(300));

assert_eq!(m.insert(30, 333), Some(300));    // update
assert_eq!(m.remove(20), Some(200));         // remove
assert_eq!(m.remove(20), None);              // absent
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```