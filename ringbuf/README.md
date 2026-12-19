# ringbuf ★ Fully Functionally Verified

Formally verified power-of-two ring buffer (FIFO queue) with proven occupancy invariants, zero-copy bulk operations, and wraparound safety.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add ringbuf
```

## Exported Public Functions & Methods

| Function | Contract |
|----------|----------|| `RingBuf::with_power_of_two(shift: u32) -> RingBuf` | Allocate ring buffer with capacity `2^shift`. Proof: capacity is exact power of two. |
| `RingBuf::capacity(&self) -> usize` | Return capacity. Proof: equals `2^shift`, never zero. |
| `RingBuf::len(&self) -> usize` | Return current occupancy. Proof: `len <= capacity` invariant maintained. |
| `RingBuf::is_empty(&self) -> bool` | Check if empty. Proof: `true` iff `len == 0`. |
| `RingBuf::is_full(&self) -> bool` | Check if full. Proof: `true` iff `len == capacity`. |
| `RingBuf::free_space(&self) -> usize` | Return free capacity. Proof: `capacity - len`. |
| `RingBuf::clear(&mut self)` | Reset to empty. Proof: `len == 0` after clear, capacity unchanged. |
| `RingBuf::push(&mut self, byte: u8) -> bool` | Push single byte. Proof: `true` if buffer was not full, `len` increases by 1. |
| `RingBuf::pop(&mut self) -> Option<u8>` | Pop single byte. Proof: `Some(b)` only if not empty, `len` decreases by 1. |
| `RingBuf::peek(&self) -> Option<u8>` | Peek without consuming. Proof: `Some(b)` only if not empty, `len` unchanged. |
| `RingBuf::push_slice(&mut self, src: &[u8]) -> usize` | Bulk push. Proof: returns bytes pushed ≤ `min(src.len(), free_space)`. |
| `RingBuf::pop_slice(&mut self, dst: &mut [u8]) -> usize` | Bulk pop. Proof: returns bytes popped ≤ `min(dst.len(), len)`. |

## Performance Design

- **Power-of-two capacity**: bitwise AND (`& (capacity - 1)`) replaces modulo for wraparound indexing.
- **Zero-copy bulk operations**: `push_slice` and `pop_slice` handle contiguous regions, splitting on wraparound for two-memcpy efficiency.
- **No allocation**: fixed-size buffer, all data stored inline.
- **Proven occupancy invariant**: `len <= capacity` maintained across all operations.

📖 [Full API reference](https://maraca.dev/seeds/ringbuf)

## License

Apache-2.0