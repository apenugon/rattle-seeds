# cobs

**100% mathematically spec-verified** Consistent Overhead Byte Stuffing (**COBS**, Cheshire & Baker 1999) encoder, strict decoder, and `0x00`-delimited wire framing for Rattle.

- **6/6 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the Cheshire & Baker specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`
- Handles all subtle COBS edge cases (empty input `-> [0x01]`, trailing `0x00`, exact 254-byte & 255-byte non-zero blocks, strict rejection of interior `0x00` and truncated blocks)

## Usage

```toml
[dependencies]
cobs = "0.1.0"
```

```rust
use cobs::{encode, decode, encode_framed, decode_framed, contains_zero};

let enc = encode(b"\x11\x22\x00\x33");
assert!(!contains_zero(enc.as_slice()));
assert_eq!(decode(enc.as_slice()).unwrap().as_slice(), b"\x11\x22\x00\x33");

let frame = encode_framed(b"hello\x00world");
assert_eq!(decode_framed(frame.as_slice()).unwrap().as_slice(), b"hello\x00world");
```
