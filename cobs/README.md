# cobs

**100% mathematically spec-verified** (`6/6 full_spec`, `0` axioms, `0` holes, `7/7` proof-level mutants killed = `100.0%`) Consistent Overhead Byte Stuffing (COBS, Cheshire & Baker 1999) encoder, strict decoder, and `0x00`-delimited wire framing for Rattle. Handles every subtle edge case — empty input, trailing zero, 254-/255-byte non-zero blocks, strict rejection of interior `0x00` and truncated blocks.

## Highlights

- **Formally Proved 254-byte block encoding:** Every public function carries an exact AnTT `ensures` postcondition tying its compiled output bit-for-bit to `specs/Lib.antt`. Handles `[0x01]` empty encoding, `[0x01, 0x01]` for single zero byte, `[0x01, 0x01, 0x01]` for double zero, and the 255-byte `[0xFF, ..., 0x02, 0xFF]` block boundary.
- **Strict decoder:** `decode` rejects empty input, any interior `0x00` byte, and truncated blocks; `decode_framed` additionally rejects missing trailing `0x00` delimiter and frames shorter than 2 bytes.
- **Wire-ready framing:** `encode_framed` = `encode(input) ++ [0x00]`, guaranteed free of interior zero bytes.

## Quick Start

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
| `max_encoded_len(n: usize) -> usize` | equals `max_encoded_len_spec`: `1` if `n == 0`, else `n + (n + 253) / 254` (worst-case overhead bound) |
| `contains_zero(xs: &[u8]) -> bool` | equals `contains_zero_spec`: true iff any byte is `0x00` |
| `encode(input: &[u8]) -> Vec<u8>` | equals `cobs_encode_spec`: 254-byte non-zero blocks, trailing-zero edge cases, `[0x01]` for empty input |
| `decode(input: &[u8]) -> Option<Vec<u8>>` | equals `cobs_decode_spec`: strict; `None` for empty, interior `0x00`, truncated block |
| `encode_framed(input: &[u8]) -> Vec<u8>` | equals `cobs_encode_framed_spec`: encoded payload + trailing `0x00` delimiter |
| `decode_framed(frame: &[u8]) -> Option<Vec<u8>>` | equals `cobs_decode_framed_spec`: strips trailing `0x00` then strict decode; `None` if missing |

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

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`6/6` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `7/7` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `3/3` passing |

## Verify

```sh
maraca audit                # 100% full_spec (6/6), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 3/3 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (7/7)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
## License

Apache-2.0 (declared in [`maraca.toml`](maraca.toml)).