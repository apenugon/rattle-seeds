# `binary_heap`

Formally verified, zero-panic binary min-heap, keyed `(priority, value)` priority queue, `heap_sort`, and exact ascending sortedness checker (`is_sorted`) for Rattle.

## Highlights

- **100% `full_functional` verified** — all 16 public functions/methods are proved `#[total]` with machine-checked AnTT contracts (`0` axioms, `0` proof holes).
- **Exact functional specs** — `is_sorted` proves exact biconditional `result ≡ is_sorted_asc items.now`; `MinHeap::peek` & `pop` prove exact root-element extraction (`result ≡ get_elem? data 0`); `KeyedMinHeap` proves exact `keys.len() == vals.len()` synchronization across `new`, `push`, and `pop`.
- **Zero `unsafe`, zero panics** — bounded 64-step sift loops (`2^64` tree depth) and Floyd's O(N) bottom-up `from_slice`.

## Quick Start

```toml
# maraca.toml
[dependencies]
binary_heap = "0.2.0"
```

```rust
use binary_heap::{KeyedMinHeap, MinHeap, heap_sort, is_sorted};

let sorted = heap_sort(&[5, 2, 9, 1, 0, 3]);
assert!(is_sorted(&sorted));
```
