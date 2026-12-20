# spsc_queue

Formally verified power-of-two Single-Producer Single-Consumer (SPSC) bounded ring queue with O(1) branchless-wrap `push`/`pop`/`peek` and batch `push_slice`/`pop_batch`. Zero division/modulo in the hot path, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add spsc_queue
```

```toml
[dependencies]
spsc_queue = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Power-of-two capacity `1 <= cap <= 1_048_576`; non-power-of-two rejected; branchless modular indexing via `sum - cap`; FIFO order guaranteed across wrap boundaries.

| Function | Proven property |
|---|---|
| `SpscQueue::new(cap) -> Option<SpscQueue>` | `None` iff `cap == 0`, `cap > 1_048_576`, or not power of two; else exact zeroed buffer |
| `capacity() -> usize` | equals fixed ring capacity `cap` |
| `len() -> usize` | equals exact queued count |
| `available() -> usize` | equals saturating `cap - count` |
| `is_empty() -> bool` | equals `eqb count 0` |
| `is_full() -> bool` | equals `cap <= count` |
| `peek() -> Option<u64>` | equals `peek_spec buf head count`: oldest item or `None` |
| `push(val) -> bool` | equals `push_spec`: write at `slot = (head + count) mod cap`, false if full |
| `pop() -> Option<u64>` | equals `pop_spec`: dequeue head, advance `head mod cap`, None if empty |
| `push_slice(items) -> usize` | equals `push_slice_spec`: batch push, returns count actually pushed |
| `pop_batch(max_items) -> Vec<u64>` | equals `pop_batch_spec`: batch pop in exact FIFO order, min of requested & available |
| `clear()` | resets `head = 0`, `count = 0`, buffer preserved |

## Usage

```rust
use spsc_queue::SpscQueue;

assert_eq!(SpscQueue::new(0), None);
assert_eq!(SpscQueue::new(3), None); // non-power-of-two rejected

let mut q = SpscQueue::new(4).unwrap();
assert_eq!(q.capacity(), 4);
assert!(q.is_empty());
assert_eq!(q.available(), 4);

// Fill to capacity
assert_eq!(q.push_slice(&[10, 20, 30, 40, 50]), 4);
assert!(q.is_full());
assert!(!q.push(99));
assert_eq!(q.peek(), Some(10));

// Pop 2, push 2 -> exercises ring wrap-around!
assert_eq!(q.pop(), Some(10));
assert_eq!(q.pop(), Some(20));
assert!(q.push(50));
assert!(q.push(60));
assert!(q.is_full());

// Batch drain in exact FIFO order across wrap boundary
let drained = q.pop_batch(10);
assert_eq!(drained, vec![30, 40, 50, 60]);
assert!(q.is_empty());
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```