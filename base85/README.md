# base85

Formally verified ZeroMQ Z85 (RFC 32) and Adobe Ascii85 binary-to-ASCII codecs with strict `u32` overflow rejection.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact alphabet / block / tail spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Tests | 2/2 passing (`maraca verify`) |
| Version | `0.1.0` |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add base85
```

```toml
[dependencies]
base85 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Alphabets pinned exactly: Z85 uses the RFC 32 85-char alphabet (`z85_char_spec` / `z85_val_spec`); Ascii85 uses the Adobe `!`–`u` range (`a85` digit mapping), with big-endian base-85 word decoding (`be32_spec`).

| Function | Proven property |
|---|---|
| `z85_encode_digit(d) -> u8` | exact RFC 32 alphabet mapping `48+d / 97+(d−10) / 65+(d−36)` / `. - : + = ^ ! / *` for `d < 85` |
| `z85_decode_char(b) -> Option<u8>` | exact inverse `z85_val_spec`; `None` for any non-Z85 byte |
| `z85_encode_u32(v) -> [u8; 5]` | equals `z85_u32_spec`: exact big-endian base-85 5-char encoding of any `u32` |
| `z85_decode_u32(c0..c4) -> Option<u32>` | equals `z85_dec_u32_spec`: `Some(v)` iff all 5 chars valid **and** `v < 2³²` (strict overflow rejection, e.g. `"#####"` → `None`) |
| `z85_encode(data) -> Option<Vec<u8>>` | equals `z85_encode_spec`: `Some(5·n chars)` iff `data.len() % 4 == 0`, else `None` |
| `z85_decode(input) -> Option<Vec<u8>>` | equals `z85_decode_spec`: `Some(4·n bytes)` iff `len % 5 == 0` and every 5-char block decodes within `u32`, else `None` |
| `ascii85_encode_u32(v) -> [u8; 5]` | equals `a85_u32_spec`: exact 5-char Adobe encoding |
| `ascii85_decode_u32(c0..c4) -> Option<u32>` | equals `a85_dec_u32_spec` with strict `u32` overflow rejection (`"uuuuu"` → `None`) |
| `ascii85_encode(data) -> Vec<u8>` | equals `a85_encode_spec`: full 5-byte blocks plus the exact partial-tail encoding for tail lengths 1–4 |
| `ascii85_decode(input) -> Option<Vec<u8>>` | equals `a85_decode_spec`: decodes full blocks plus the exact tail spec; `None` on invalid length (`len % 5 == 1`), bad bytes, whitespace, or overflow |

## Usage

```rust
use base85::{z85_decode, z85_encode, ascii85_decode, ascii85_encode};

// Official ZeroMQ RFC 32 vector
let raw: [u8; 8] = [0x86, 0x4F, 0xD2, 0x6F, 0xB5, 0x59, 0xF7, 0x5B];
let enc = z85_encode(&raw).unwrap();
assert_eq!(enc.as_slice(), b"HelloWorld");
assert_eq!(z85_decode(enc.as_slice()).unwrap().as_slice(), raw.as_slice());

assert_eq!(z85_encode(b"abc"), None);  // length must be a multiple of 4
assert_eq!(z85_decode(b"#####"), None); // 85^5 - 1 overflows u32

// Adobe Ascii85 with partial tails
assert_eq!(ascii85_encode(b"Man ").as_slice(), b"9jqo^");
assert_eq!(ascii85_decode(b"9jqo^").unwrap().as_slice(), b"Man ");

assert!(ascii85_decode(b"a").is_none());   // length ≡ 1 (mod 5)
assert!(ascii85_decode(b"uuuuu").is_none()); // u32 overflow rejected
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (10/10)
maraca audit                        # 10/10 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 2/2 test passing
```