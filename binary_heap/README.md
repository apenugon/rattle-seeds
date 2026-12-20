# binary_heap

Formally verified binary min-heap, keyed `(priority, value)` min-heap, `heap_sort`, and ascending sortedness checker. Zero panics, zero recursion — bounded 64-step sift loops and Floyd O(N) bottom-up heapify.

| | |
|---|---|
| Version | `0.2.1` |
| Verification | **100% `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (16/16, `maraca audit --mutate`) |
| Tests | 6/6 passing (`maraca verify`) |
| Runtime | zero `unsafe`, zero panics |

## Install

```sh
maraca add binary_heap
```

```toml
[dependencies]
binary_heap = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `MinHeap::new() / with_capacity(cap)` | `result.data ≡ []` |
| `MinHeap::len()` | equals `length self.now.data` |
| `MinHeap::is_empty()` | equals `length data == 0` |
| `MinHeap::peek()` | equals `get_elem? data 0` (root) |
| `MinHeap::push(val)` | `self.new.data ≡ heap_push_spec self.old.data val` (exact 64-step sift-up) |
| `MinHeap::pop()` | result equals `get_elem? data 0`; `self.new.data ≡ heap_pop_spec self.old.data` (root extract + 64-step sift-down) |
| `from_slice(items) -> MinHeap` | `result.data ≡ heapify_spec items` (Floyd O(N) bottom-up heapify) |
| `is_sorted(items) -> bool` | equals `is_sorted_asc items` (non-decreasing check) |
| `heap_sort(items) -> Vec<u64>` | equals `heap_sort_spec items` (repeated-pop drain; non-decreasing output) |
| `KeyedMinHeap::new()` | empty `(keys, vals)` |
| `KeyedMinHeap::peek()` | equals `keyed_peek_spec`: `Some((keys[0], vals[0]))` or `None` |
| `KeyedMinHeap::push(pri, val)` | `self.new ≡ keyed_push_spec self.old pri val` (parallel-array sift-up) |
| `KeyedMinHeap::pop()` | result equals `keyed_pop_result_spec`; `self.new ≡ keyed_pop_state_spec self.old` |

## Usage

```rust
use binary_heap::{KeyedMinHeap, MinHeap, from_slice, heap_sort, is_sorted};

// heap_sort
let items: [u64; 8] = [5, 2, 9, 1, 5, 7, 0, 3];
let sorted = heap_sort(&items);
assert!(is_sorted(&sorted));
assert_eq!(sorted[0], 0);
assert_eq!(sorted[7], 9);

// MinHeap push/pop
let mut h = MinHeap::new();
for v in [9u64, 5, 12, 1, 7] { h.push(v); }
assert_eq!(h.peek(), Some(1));
assert_eq!(h.pop(), Some(1));
assert_eq!(h.pop(), Some(5));

// KeyedMinHeap for Dijkstra
let mut q = KeyedMinHeap::new();
for (pri, node) in [(8u64, 0u64), (4, 1), (1, 2), (4, 3), (2, 4)] {
    q.push(pri, node);
}
assert_eq!(q.pop(), Some((1, 2)));
assert_eq!(q.pop(), Some((2, 4)));
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (16/16)
maraca audit                        # 16/16 full_spec, 0 axioms, 0 proof holes, PASSED ✓
```