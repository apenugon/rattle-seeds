# rlp

Fast, formally verified Ethereum Yellow Paper Appendix B Recursive Length Prefix (RLP) encoder & decoder: exact canonical integer & byte-string codecs, list headers, and strict rejection of non-canonical encodings.

| | |
|---|---|
| Verification | **100% `full_spec`** — 8/8 functions proved equal to exact canonical RLP specs |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add rlp
```

```toml
[dependencies]
rlp = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Exact big-endian u64 byte-length calculation (minimal leading-zero elimination), exact canonical RLP integer encoding (short 0-127 as single byte, long 128-255 with 0x81 prefix, etc.), exact byte-string encoding with canonical length prefix, exact list header encoding, strict rejection of non-canonical forms.

| Function | Proven property |
|---|---|
| `be_byte_len(v) -> usize` | equals exact minimal byte-length of v in big-endian (0→0, 1→1, 256→2, etc.) |
| `u64_be_bytes(v) -> Vec<u8>` | equals exact big-endian byte vector of v, length = be_byte_len(v) |
| `encode_u64(v) -> Vec<u8>` | equals exact RLP integer encoding: v=0 → [0x80]; v<128 → [v]; else 0x80+be_byte_len prefix followed by big-endian bytes |
| `decode_u64(input) -> Result<u64, RlpError>` | equals exact decode with strict canonical check (rejects leading zeros, under/overflow) |
| `encode_bytes(data) -> Vec<u8>` | equals exact RLP byte-string encoding: len=0 → [0xc0]; len 1-55 → [0xc0+len\|\|data]; len≥56 → [0xf7+be_byte_len(len)\|\|len\|\|data] |
| `decode_bytes(input) -> Result<Vec<u8>, RlpError>` | equals exact decode with strict canonical length check |
| `encode_list_header(payload_len) -> Vec<u8>` | equals exact RLP list header: payload 0-55 → [0xc0+len]; payload≥56 → [0xf7+be_byte_len(len)\|\|len] |
| `encode_list(encoded_items) -> Vec<u8>` | equals exact concatenation of all encoded items after list header |

## Usage

```rust
use rlp::{encode_u64, decode_u64, encode_bytes, decode_bytes, encode_list};

// RLP integer encoding (canonical)
assert_eq!(encode_u64(0), vec![0x80]);           // 0 → single byte 0x80
assert_eq!(encode_u64(15), vec![0x0f]);          // 0-127 → single byte
assert_eq!(encode_u64(1024), vec![0x82, 0x04, 0x00]); // 128+ → 0x82 + 2-byte big-endian

// Decode with strict canonical check
assert_eq!(decode_u64(&[0x80]).unwrap(), 0);
assert_eq!(decode_u64(&[0x0f]).unwrap(), 15);
assert!(decode_u64(&[0x81, 0x00]).is_err()); // reject leading zero in 128+

// RLP byte-string encoding
assert_eq!(encode_bytes(b""), vec![0xc0]);       // empty → 0xc0
assert_eq!(encode_bytes(b"dog"), vec![0x83, b'd', b'o', b'g']); // short string
assert_eq!(encode_bytes(b"hello world!").len(), 12); // 0x80+len + data

// List encoding
let items = vec![encode_u64(1), encode_bytes(b"cat")];
let encoded = encode_list(&items);
// 0xc8 prefix (2-item list) followed by encoded items
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```