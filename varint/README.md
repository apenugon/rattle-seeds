# varint

Formally verified Protobuf / WebAssembly / SQLite unsigned LEB128 and ZigZag signed varint codec. Exact minimal encoder, strict truncation/overflow decoder, and exact ZigZag `i64` bijection. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (7/7, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]`; 3/3 unit tests passing |

## Install

```sh
maraca add varint
```

```toml
[dependencies]
varint = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The ZigZag bijection over ℤ, minimal LEB128 byte length (fuel-bounded to 10, covering all of `u64 < 2^64`), and the strict decoder that rejects empty input, truncated continuation bytes, `>10`-byte streams, and 10th-byte `payload > 1` overflow are each defined exactly.

| Function | Proven property |
|---|---|
| `zigzag_encode_i64(n) -> u64` | equals `zigzag_encode_spec`: `0→0, -1→1, 1→2, i64::MIN→u64::MAX` |
| `zigzag_decode_i64(u) -> i64` | equals `zigzag_decode_spec`: exact inverse of `zigzag_encode_i64` |
| `encoded_len_u64(v) -> usize` | equals `encoded_len_spec`: `1 ≤ result ≤ 10` |
| `encode_u64(v) -> Vec<u8>` | equals `leb128_encode_spec`: minimal 7-bit LEB128 encoding |
| `decode_u64(bs) -> Option<(u64, usize)>` | equals `leb128_decode_spec`: strict decode returning value & bytes consumed |
| `encode_i64(n) -> Vec<u8>` | equals `encode_i64_spec`: ZigZag + LEB128 |
| `decode_i64(bs) -> Option<(i64, usize)>` | equals `decode_i64_spec`: LEB128 + ZigZag |

## Usage

```rust
use varint::{decode_i64, decode_u64, encode_i64, encode_u64, zigzag_encode_i64};

// Minimal LEB128 (300 = 0xac 0x02)
let buf = encode_u64(300);
assert_eq!(buf.as_slice(), &[0xac, 0x02]);
assert_eq!(decode_u64(&buf), Some((300, 2)));

// ZigZag maps small negatives to small unsigned values
assert_eq!(zigzag_encode_i64(-1), 1);
assert_eq!(zigzag_encode_i64(i64::MIN), u64::MAX);

// Signed codec round-trips
assert_eq!(decode_i64(&encode_i64(-1)), Some((-1, 1)));
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (7/7)
maraca audit                       # 100% full_spec (7/7), 0 axioms, 0 proof holes
```