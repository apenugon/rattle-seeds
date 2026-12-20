# ringbuf

Formally verified power-of-two bitmask FIFO circular byte ring buffer with zero-branch index masking and bulk `push_slice` / `pop_slice` transfers.

| | |
|---|---|
| Verification | **100% `full_spec`** — every operation proved against the exact FIFO / wraparound indexing spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, branchless `& mask` indexing, no allocation per operation |

## Install

```sh
maraca add ringbuf
```

```toml
[dependencies]
ringbuf = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `RingBuf::with_power_of_two(shift) -> RingBuf` | requires `shift ≤ 26` (capacity up to 64 MiB); exact `capacity = 2^shift`, empty (`len = 0`, `head = 0`) |
| `capacity() / len() -> usize` | exact `length buf` / `len` fields |
| `is_empty() -> bool` | equals `is_empty_spec`: `len == 0` |
| `is_full() -> bool` | equals `is_full_spec`: `cap ≤ len` |
| `free_space() -> usize` | equals `free_space_spec`: `cap − len` (saturating) |
| `clear()` | resets to the exact empty state (`len = 0`, `head = 0`) |
| `push(byte) -> bool` | exact single-byte append at wraparound position `next_head_spec`; `false` iff full, state unchanged |
| `pop() -> Option<u8>` | equals `pop_spec`: `Some(buf[(head + ...) % cap])` in FIFO order, `None` iff empty |
| `peek() -> Option<u8>` | equals `pop_spec` without mutating: front byte in FIFO order, `None` iff empty |
| `push_slice(src) -> usize` | equals `push_slice_count_spec`: writes `min(src.len(), free_space())` bytes with exact two-segment wraparound copy |
| `pop_slice(dst) -> usize` | equals `pop_slice_count_spec`: reads `min(dst.len(), len)` bytes with exact two-segment wraparound drain |

## Usage

```rust
use ringbuf::RingBuf;

let mut rb = RingBuf::with_power_of_two(3); // capacity 8
assert!(rb.is_empty());
assert_eq!(rb.free_space(), 8);
assert_eq!(rb.pop(), None);
assert_eq!(rb.peek(), None);

// FIFO order, then wraparound past index 7 -> 0
assert_eq!(rb.push_slice(b"hello"), 5);
assert_eq!(rb.peek(), Some(b'h'));
assert_eq!(rb.pop(), Some(b'h'));
assert_eq!(rb.pop(), Some(b'e'));

assert_eq!(rb.push_slice(b"123456"), 5); // only 5 free slots left
assert!(rb.is_full());
assert!(!rb.push(b'X'));                 // push reports false when full

let mut out: [u8; 8] = [0; 8];
assert_eq!(rb.pop_slice(out.as_mut_slice()), 8);
assert_eq!(out.as_slice(), b"llo12345"); // exact wraparound drain
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```