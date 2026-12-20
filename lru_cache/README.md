# lru_cache

Fast, formally verified, zero-panic, bounded-capacity O(1) LRU cache (`u64` → `u64`) using a flat, cache-friendly linked-index array: `get` promotes to MRU, `put` evicts LRU and returns the evicted pair. All 11 public methods proved equal to the exact recency-ordered specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public method proved against exact LRU specs |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 6 tests passed) |
| Proof mutation kill rate | **100%** (12/12 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; zero panics (`#[total]`); capacity bounded ≤ 4096 |

## Install

```sh
maraca add lru_cache
```

```toml
[dependencies]
lru_cache = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

Specs pin exact functional lookup (`lookup_kv`), the MRU-head invariant (index 0), key absence after `remove`, exact LRU retrieval, and capacity-bounded eviction.

| Method | Proven property |
|---|---|
| `LruCache::new(cap: usize)` | `cap ≤ 4096` precondition; empty, `capacity() ≡ cap` |
| `len(&self) -> usize` | ≡ exact live entry count, `≤ capacity` |
| `capacity(&self) -> usize` | ≡ construction capacity |
| `is_empty(&self) -> bool` | ≡ `len() == 0` |
| `clear(&mut self)` | exact reset: `len() == 0`, capacity preserved |
| `peek(&self, key: u64) -> Option<u64>` | ≡ `lookup_kv keys vals key`: exact value or `None`, **no recency change** |
| `contains(&self, key: u64) -> bool` | ≡ `is_some_opt (lookup_kv ...)` |
| `get(&mut self, key: u64) -> Option<u64>` | ≡ exact lookup **and** promotes the entry to MRU (index 0) |
| `put(&mut self, key: u64, val: u64) -> Option<(u64, u64)>` | inserts/updates as MRU; on full cache evicts exact LRU pair and returns it |
| `remove(&mut self, key: u64) -> Option<u64>` | ≡ `key_absent keys key` postcondition: removed key provably absent, returns its value |
| `peek_lru(&self) -> Option<(u64, u64)>` | `None` iff empty; else exactly `(keys[last], vals[last])` |

## Usage

```rust
use lru_cache::LruCache;

let mut c = LruCache::new(3);
assert_eq!(c.put(1, 10), None);
assert_eq!(c.put(2, 20), None);
assert_eq!(c.put(3, 30), None);
assert_eq!(c.peek_lru(), Some((1, 10)));

assert_eq!(c.put(4, 40), Some((1, 10))); // evicts LRU
assert!(!c.contains(1));

// get promotes to MRU
assert_eq!(c.get(1), None);
assert_eq!(c.get(4), Some(40));
assert_eq!(c.peek_lru(), Some((3, 30)));
assert_eq!(c.put(5, 50), Some((3, 30))); // 3 is now LRU, not 4
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (11/11), 0 axioms, 0 holes, 12/12 mutants killed
maraca verify           # VERIFIED ✔ — 6 tests passed, 0 proof holes
```