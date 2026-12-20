# lru_cache

Fast, formally verified, zero-panic, bounded-capacity O(1) LRU cache (u64 → u64) using flat, cache-friendly linked-index array. Every public function proved equal to exact recency-ordered parallel key/value list specifications.

| | |
|---|---|
| Verification | **100% `full_spec`** — 11/11 functions proved against exact LRU recency-order specs |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add lru_cache
```

```toml
[dependencies]
lru_cache = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

Exact functional map lookup in recency-ordered parallel lists, MRU head invariant (index 0), key absence after remove, exact LRU retrieval, capacity-bounded put eviction (returns evicted pair), get promotes to MRU.

| Function | Proven property |
|---|---|
| `LruCache::new(capacity)` | proves capacity ≤ 4096, all entries initialized to sentinel 0 |
| `len() -> usize` | equals exact live entry count (≤ capacity) |
| `capacity() -> usize` | equals the construction capacity |
| `is_empty() -> bool` | equals (len == 0) |
| `peek(key) -> Option<u64>` | equals `lookup_kv` on internal recency lists |
| `get(key) -> Option<u64>` | equals `peek` + promotes to MRU (moves key/value to index 0) |
| `contains(key) -> bool` | equals (peek is some) |
| `peek_lru() -> Option<(u64,u64)>` | equals (key at index len-1, value at index len-1), or none if empty |
| `put(key, val) -> Option<(u64,u64)>` | equals `lookup_kv` at index 0 after insert; if full, evicts tail (returns evicted pair) |
| `remove(key) -> Option<u64>` | proves key absent from recency lists after removal |

## Usage

```rust
use lru_cache::LruCache;

let mut cache = LruCache::new(3);
assert!(cache.is_empty());

// Insert without eviction
assert_eq!(cache.put(1, 10), None);
assert_eq!(cache.put(2, 20), None);
assert_eq!(cache.put(3, 30), None);
assert_eq!(cache.len(), 3);

// LRU is key 1
assert_eq!(cache.peek_lru(), Some((1, 10)));

// Get promotes to MRU
assert_eq!(cache.get(1), Some(10));
assert_eq!(cache.peek_lru(), Some((2, 20))); // now key 2 is LRU

// Eviction on overflow
let evicted = cache.put(4, 40); // evicts key 2
assert_eq!(evicted, Some((2, 20)));
assert_eq!(cache.len(), 3);
assert!(!cache.contains(2));
assert!(cache.contains(4));

// Remove
let val = cache.remove(3);
assert_eq!(val, Some(30));
assert!(!cache.contains(3));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```