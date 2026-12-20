# cobs

Formally verified Consistent Overhead Byte Stuffing (COBS, Cheshire & Baker 1999) encoder, strict decoder, and `0x00`-delimited wire framing. Handles every subtle edge case — empty input, trailing zero, 254-/255-byte non-zero blocks, strict rejection of interior `0x00` and truncated blocks.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the Cheshire & Baker spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add cobs
```

```toml
[dependencies]
cobs = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `max_encoded_len(n) -> usize` | equals `max_encoded_len_spec`: `1` if `n==0`, else `n + (n + 253)/254` (worst-case overhead bound) |
| `contains_zero(xs) -> bool` | equals `contains_zero_spec`: true iff any byte is `0x00` |
| `encode(input) -> Vec<u8>` | equals `cobs_encode_spec`: 254-byte non-zero blocks, trailing-zero edge cases, `[0x01]` for empty input |
| `decode(input) -> Option<Vec<u8>>` | equals `cobs_decode_spec`: strict; `None` for empty, interior `0x00`, truncated block |
| `encode_framed(input) -> Vec<u8>` | equals `cobs_encode_framed_spec`: encoded payload + trailing `0x00` delimiter |
| `decode_framed(frame) -> Option<Vec<u8>>` | equals `cobs_decode_framed_spec`: strips trailing `0x00` then strict decode; `None` if missing |

## Usage

```rust
use cobs::{contains_zero, decode, encode, encode_framed, decode_framed};

// Cheshire & Baker vectors
assert_eq!(encode(b"").as_slice(),         b"\x01");
assert_eq!(encode(b"\x00").as_slice(),     b"\x01\x01");
assert_eq!(encode(b"\x00\x00").as_slice(), b"\x01\x01\x01");
assert_eq!(encode(b"\x11\x22\x00\x33").as_slice(), b"\x03\x11\x22\x02\x33");

let enc = encode(b"\x11\x22\x00\x33");
assert!(!contains_zero(enc.as_slice()));
assert_eq!(decode(enc.as_slice()).unwrap().as_slice(), b"\x11\x22\x00\x33");

// Wire-ready framing with trailing 0x00 delimiter
let frame = encode_framed(b"hi\x00there");
assert_eq!(frame[frame.len() - 1], 0);
assert_eq!(decode_framed(frame.as_slice()).unwrap().as_slice(), b"hi\x00there");

// Strict rejections
assert!(decode(b"").is_none());
assert!(decode(b"\x03\x11").is_none());       // truncated block
assert!(decode_framed(b"\x01\x01").is_none()); // missing trailing 0x00
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```