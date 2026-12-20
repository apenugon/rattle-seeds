# spsc_queue

**100% mathematically spec-verified** (`12/12 full_spec`, `0` axioms, `0` holes, `15/15` proof-level mutants killed = `100.0%`) power-of-two Single-Producer Single-Consumer (SPSC) bounded ring queue of `u64` elements with O(1) branchless-wrap `push`/`pop`/`peek` and batch `push_slice`/`pop_batch` — zero division/modulo in the hot path, zero `unsafe`.

## Highlights

- **Exact ring semantics in AnTT:** every operation is proved equal to a value-level spec (`push_spec`, `pop_spec`, `peek_spec`, `push_slice_spec`, `pop_batch_spec`) in `specs/Lib.antt`, including the post-state of buffer, head, and count.
- **Branchless wrap:** slot selection uses `sum < cap ? sum : sum - cap` (spec `ring_slot`), never `%`; head advance uses `ring_next`.
- **Capacity gate:** `valid_cap_b` accepts `1 <= cap <= 1_048_576` only when `cap` is a power of two; `new` returns `None` otherwise.
- **Batch ops:** `push_slice` pushes as many as fit and returns the exact pushed count; `pop_batch` drains in exact FIFO order across wrap boundaries.

## Install

```sh
maraca add spsc_queue
```

```toml
[dependencies]
spsc_queue = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `SpscQueue::new(cap) -> Option<SpscQueue>` | `None` iff `valid_cap_b cap ≡ false`; else exact zeroed buffer, `cap`/`head`/`count` per spec |
| `capacity() -> usize` | equals fixed ring capacity `cap` |
| `len() -> usize` | equals exact queued count |
| `available() -> usize` | equals saturating `cap - count` |
| `is_empty() -> bool` | equals `count == 0` |
| `is_full() -> bool` | equals `cap <= count` |
| `peek() -> Option<u64>` | equals `peek_spec`: oldest item or `None` when empty |
| `push(val) -> bool` | equals `push_spec`: exact `(ok, buf', count')` transition, head unchanged |
| `pop() -> Option<u64>` | equals `pop_spec`: exact `(value, head', count')` FIFO transition |
| `push_slice(items) -> usize` | equals `push_slice_spec`: exact pushed count and post-state |
| `pop_batch(max) -> Vec<u64>` | equals `pop_batch_spec`: exact FIFO-ordered drained list and post-state |
| `clear()` | resets `head`/`count` to `0`, buffer unchanged |

## Usage

```rust
use spsc_queue::SpscQueue;

let mut q = SpscQueue::new(4).unwrap();
assert_eq!(SpscQueue::new(3), None); // non-power-of-two rejected

assert_eq!(q.push_slice(&[10, 20, 30, 40, 50]), 4); // fills, drops the rest
assert!(q.is_full());

assert_eq!(q.pop(), Some(10));
assert!(q.push(50)); // wrap-around slot reuse
assert!(q.push(60));

assert_eq!(q.pop_batch(10), vec![30, 40, 50, 60]); // FIFO across wrap
assert!(q.is_empty());
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (15/15)
maraca audit                       # 12/12 full_spec — Fully Spec-Verified, PASSED
```

## License

Apache-2.0.