# punycode

Formally verified RFC 3492 Punycode (Bootstring) encoder and decoder, with exact base-36 digit codec, bias adaptation, and variable-length integer encoding — zero `unsafe`, zero panics.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved bit-for-bit equal to the exact RFC 3492 mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (7/7, `maraca audit --mutate`) |
| Tests passed | **1** (`maraca verify`) |
| Runtime | zero `unsafe`; every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add punycode
```

```toml
[dependencies]
punycode = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

RFC 3492 constants pinned exactly: `BASE = 36`, `TMIN = 1`, `TMAX = 26`, `SKEW = 38`, `DAMP = 700`, `INITIAL_BIAS = 72`, `INITIAL_N = 128`, `MAX_CODEPOINT = 0x10_FFFF`.

| Function | Proven property |
|---|---|
| `encode_digit(d: u32) -> u8` | equals `encode_digit_spec`: exact RFC 3492 §5 base-36 digit map (`0..=25 → 'a'..='z'`, `26..=35 → '0'..='9'`) |
| `decode_digit(b: u8) -> Option<u32>` | equals `decode_digit_spec`: exact inverse of `encode_digit` on `a-z`/`A-Z`/`0-9`, `None` otherwise |
| `threshold(k: u32, bias: u32) -> u32` | equals `threshold_spec`: RFC 3492 §6.1 threshold with `TMIN`/`TMAX` clamps, output in `1..=26` |
| `adapt_bias(delta: u32, num_points: u32, first_time: bool) -> u32` | equals `adapt_bias_spec`: RFC 3492 §6.1 bias adaptation, bounded output (≤ 1000) |
| `encode_varint(delta: u32, bias: u32) -> Vec<u8>` | equals `encode_varint_spec`: exact RFC 3492 §6.3 generalized variable-length integer encoding |
| `encode(codepoints: &[u32]) -> Option<Vec<u8>>` | equals `punycode_encode_spec`: full RFC 3492 encoder; `None` iff any codepoint > `0x10FFFF`; output ≤ 1024 bytes |
| `decode(input: &[u8]) -> Option<Vec<u32>>` | equals `punycode_decode_spec`: full RFC 3492 decoder; rejects bad digits, non-ASCII basic prefix, truncation, and arithmetic overflow |

## Usage

```rust
use punycode::{decode, encode};

// RFC 3492 official test vectors
let buecher: [u32; 6] = [0x42, 0xFC, 0x63, 0x68, 0x65, 0x72]; // "Bücher"
assert_eq!(encode(&buecher).unwrap().as_slice(), b"Bcher-kva");
assert_eq!(decode(b"Bcher-kva").unwrap().as_slice(), buecher.as_slice());

let sym: [u32; 3] = [0x2603, 0x2D, 0x2318];
assert_eq!(encode(&sym).unwrap().as_slice(), b"--dqo34k");

// Out-of-range codepoint and malformed input rejected
assert_eq!(encode(&[0x11_0000]), None);
assert_eq!(decode(b"Bcher-!!!"), None);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (7/7)
maraca audit                       # 100% full_spec (7/7), 0 axioms, 0 proof holes
```