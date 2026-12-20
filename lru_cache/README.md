# `lru_cache`

Fast, zero-panic, formally verified bounded-capacity LRU cache (`u64 -> u64`) for Rattle.

## Highlights

- **100% `full_functional` verified** — all 11 public methods (`new`, `len`, `capacity`, `is_empty`, `clear`, `peek`, `contains`, `get`, `put`, `remove`, `peek_lru`) are proved `#[total]` with machine-checked AnTT contracts (`0` axioms, `0` proof holes).
- **L1-cache-friendly contiguous recency array** — bounded capacity `cap <= 4096`, zero pointer chasing, zero `unsafe`, zero panics.
- **Proved invariants** — `put` preserves `len <= cap` and `cap`; `get` preserves `len` and `cap`; `remove` guarantees `len <= old.len`; `clear` resets `len == 0` while preserving `cap`.

## Quick Start

```toml
# maraca.toml
[dependencies]
lru_cache = "0.1.0"
```

```rust
use lru_cache::LruCache;

let mut cache = LruCache::new(128);
cache.put(1, 42);
assert_eq!(cache.get(1), Some(42));
```
