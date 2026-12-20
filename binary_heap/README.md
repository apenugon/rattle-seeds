# `binary_heap`

Formally verified, zero-panic binary min-heap, keyed `(priority, value)` priority queue, `heap_sort`, and exact ascending sortedness checker (`is_sorted`) for Rattle.

## Highlights

- **16/16 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`16/16` proof-mutation kill rate (100.0%)** via `maraca shake --mutate`).
- **Complete value-level state-transition specs in `specs/Lib.antt`:**
  - `MinHeap::new` / `with_capacity`: `result.data ≡ []`
  - `MinHeap::push`: `self.new.data ≡ heap_push_spec self.old.data val` (exact 64-step sift-up)
  - `MinHeap::pop`: `result ≡ get_elem? self.old.data 0` and `self.new.data ≡ heap_pop_spec self.old.data` (exact root extraction + 64-step sift-down)
  - `from_slice`: `result.data ≡ heapify_spec items.now` (exact Floyd O(N) bottom-up heapify)
  - `heap_sort`: `result ≡ heap_sort_spec items.now` (exact repeated-pop drain)
  - `is_sorted`: `result ≡ is_sorted_asc items.now`
  - `KeyedMinHeap::new` / `peek` / `push` / `pop`: exact `keyed_peek_spec`, `keyed_push_spec`, `keyed_pop_result_spec`, and `keyed_pop_state_spec` over parallel `(keys, vals)` arrays.
- **Zero `unsafe`, zero panics** — bounded 64-step sift loops (`2^64` tree depth) and Floyd's O(N) bottom-up `from_slice`.

## Quick Start

```toml
# maraca.toml
[dependencies]
binary_heap = "0.2.1"
```

```rust
use binary_heap::{KeyedMinHeap, MinHeap, heap_sort, is_sorted};

let sorted = heap_sort(&[5, 2, 9, 1, 0, 3]);
assert!(is_sorted(&sorted));
```
