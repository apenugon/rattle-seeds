# ringbuf

Power-of-two circular FIFO byte ring buffer with exact wraparound indexing, O(1) single-byte operations, and bulk slice transfers.

| | |
|---|---|
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **12/12 `full_spec`** — every public method proved against the FIFO spec in `specs/Lib.antt` |
| Axioms / holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (14/14, `maraca audit --mutate`) |
| Runtime | zero dependencies, zero `unsafe` |

## Install

```sh
maraca add ringbuf
```

```toml
[dependencies]
ringbuf = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Capacity is always a power of two selected by `shift <= 26`. Occupancy, head movement, tail position, free space, and bulk transfer counts are specified with modulo-capacity arithmetic.

| Function | Proven property |
|---|---|
| `with_power_of_two(shift)` | capacity `2^shift`, mask `2^shift - 1`, empty buffer |
| `capacity() -> usize` | equals backing buffer length |
| `len() -> usize` | equals exact occupied byte count |
| `is_empty() -> bool` | equals `len == 0` |
| `is_full() -> bool` | equals `len >= capacity` |
| `free_space() -> usize` | equals `capacity - len`, saturated at zero |
| `clear()` | resets head and length in O(1) |
| `push(byte) -> bool` | exact single-byte append or full rejection |
| `pop() -> Option<u8>` | exact oldest byte read and head advance |
| `peek() -> Option<u8>` | exact oldest byte without removing it |
| `push_slice(src) -> usize` | exact copied count and wraparound source positions |
| `pop_slice(dst) -> usize` | exact copied count, destination bytes, and head advance |

## Usage

```rust
use ringbuf::RingBuf;

let mut rb = RingBuf::with_power_of_two(3); // capacity 8
assert_eq!(rb.push_slice(b"hello"), 5);
assert_eq!(rb.pop(), Some(b'h'));
assert_eq!(rb.free_space(), 4);

let mut out = [0u8; 8];
assert_eq!(rb.push_slice(b"123456"), 5);
assert_eq!(rb.pop_slice(&mut out), 8);
assert_eq!(&out, b"llo12345");
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (14/14)
maraca audit                       # 12/12 full_spec — Fully Spec-Verified, PASSED
```