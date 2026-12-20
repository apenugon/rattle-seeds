# ringbuf

Formally verified power-of-two circular FIFO byte ring buffer with exact wraparound bulk slice I/O. Every public function proved equal to exact byte-level FIFO specs with bounded read/write positions.

| | |
|---|---|
| Verification | **100% `full_spec`** — 12/12 functions proved against exact circular FIFO specifications |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add ringbuf
```

```toml
[dependencies]
ringbuf = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Exact power-of-two capacity (bitmask addressing), exact FIFO byte semantics with read_pos and write_pos modulo capacity, exact bulk slice write with wraparound, exact bulk slice read with wraparound, exact length and capacity invariants.

| Function | Proven property |
|---|---|
| `RingBuf::new(capacity_bits)` | proves capacity = 1<<capacity_bits, capacity_bits ≤ 30, all positions = 0 |
| `capacity() -> usize` | equals exact 1<<capacity_bits |
| `len() -> usize` | equals exact (write_pos - read_pos) & capacity_mask |
| `is_empty() -> bool` | equals (len == 0) |
| `is_full() -> bool` | equals (len == capacity) |
| `push(byte) -> bool` | equals exact byte write: if full, false; else write at write_pos & mask, increment write_pos |
| `pop() -> Option<u8>` | equals exact byte read: if empty, None; else read at read_pos & mask, increment read_pos |
| `write_slice(data) -> usize` | equals exact bulk write: writes min(data.len(), available_space) bytes, returns count written |
| `read_slice(out) -> usize` | equals exact bulk read: reads min(out.len(), available_bytes) bytes with wraparound, returns count read |
| `peek() -> Option<u8>` | equals read without advancing read_pos |

## Usage

```rust
use ringbuf::RingBuf;

let mut buf = RingBuf::new(3); // capacity 8 (2^3)
assert_eq!(buf.capacity(), 8);
assert!(buf.is_empty());

// Push single bytes
assert!(buf.push(b'A'));
assert!(buf.push(b'B'));
assert_eq!(buf.len(), 2);

// Bulk write with wraparound
let mut data = vec![b'C'; 10];
let written = buf.write_slice(&data);
assert_eq!(written, 6); // 8 capacity - 2 used = 6 free

// Read with wraparound
let mut out = [0u8; 4];
let read = buf.read_slice(&mut out);
assert_eq!(read, 4);
assert_eq!(&out, b"ABCD");

// Peek (read without advancing)
assert_eq!(buf.peek(), Some(b'E'));

// Pop single byte
assert_eq!(buf.pop(), Some(b'E'));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```