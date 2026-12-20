# btree_map

Cache-friendly ordered `u64 -> u64` map with binary-search `get`, `lower_bound`, `upper_bound`, and `range_count`, plus O(1) min/max access and sorted-preserving `insert`/`remove`.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **13/13 `full_spec`** — every public method proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / holes | **0 / 0** |
| Runtime | zero dependencies, zero `unsafe`, zero recursion |

## Install

```sh
maraca add btree_map
```

```toml
[dependencies]
btree_map = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Backed by parallel sorted `keys` and `vals` arrays. Keys are strictly ascending; searches use bounded fuel equal to the current length.

| Function | Proven property |
|---|---|
| `new() -> BTreeMap` | empty: `keys ≡ []` and `vals ≡ []` |
| `len() -> usize` | equals `length keys` |
| `is_empty() -> bool` | equals `length keys == 0` |
| `is_sorted() -> bool` | equals `is_sorted_spec` strict ascending check |
| `lower_bound(key) -> usize` | first index with `keys[i] >= key`, or `len` |
| `upper_bound(key) -> usize` | first index with `keys[i] > key`, or `len` |
| `get(key) -> Option<u64>` | equals `get_spec`: `Some(vals[i])` iff key exists |
| `contains_key(key) -> bool` | equals `contains_spec`: `get` is `Some` |
| `min_entry() -> Option<(u64, u64)>` | equals `min_entry_spec`: first sorted entry or `None` |
| `max_entry() -> Option<(u64, u64)>` | equals `max_entry_spec`: last sorted entry or `None` |
| `range_count(lo, hi_excl) -> usize` | equals `upper_bound(hi) - lower_bound(lo)`, zero when reversed |
| `insert(key, val) -> Option<u64>` | equals `insert_spec`: old value on update, `None` on fresh insert |
| `remove(key) -> Option<u64>` | equals `remove_spec`: removed value or `None` |

## Usage

```rust
use btree_map::BTreeMap;

let mut m = BTreeMap::new();
for k in [30u64, 10, 50, 20, 40] { m.insert(k, k * 10); }
assert!(m.is_sorted());
assert_eq!(m.lower_bound(25), 1);
assert_eq!(m.upper_bound(30), 2);
assert_eq!(m.range_count(15, 45), 3);
assert_eq!(m.insert(30, 333), Some(300));
assert_eq!(m.remove(20), Some(200));
```

## Verify

```sh
maraca audit
```