# base64

Formally verified RFC 4648 standard Base64 SIMD (`VPSHUFB`) encoder and decoder, with the `u8x16` + `u32x4` kernel proved bit-for-bit identical to the exact RFC 4648 spec in `specs/Lib.antt`.

| | |
|---|---|
| Version | `0.4.0` |
| Verification | **100% `full_spec` (8/8)** — every public function proved byte-for-byte equal to the exact RFC 4648 spec (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (7/7, `maraca audit --mutate`) |
| Tests | 10/10 passing (`maraca verify`, VERIFIED ✔) |
| Runtime | zero `unsafe`; SIMD fast path (Threadripper PRO 9955WX): 662.26 ns/1KB encode, 657.62 ns/1KB decode, 46.72 ns/64B encode |

## Install

```sh
maraca add base64
```

```toml
[dependencies]
base64 = "0.4.0"
```

## Proven API (`specs/Lib.antt`)

RFC 4648 Sections 4 & 5: the sextet ↔ ASCII bijection (`sextet_to_ascii`, `ascii_to_sextet`) and 3-byte ↔ 4-sextet bit packing (`pack_triplet_spec`, `unpack_quad_spec`) are pinned exactly. The `VPSHUFB` SIMD encoder maps 12B → 16B per iteration; the SIMD decoder maps 16 chars → 12B/iter. Both are formally **proved byte-for-byte identical** to textbook sequential processing. The decoder rejects non-alphabet bytes, interior/malformed `=` padding, and invalid lengths — each with an exact error tag.

| Function | Proven property |
|---|---|
| `encode_sextet(v: u8) -> u8` | equals `sextet_to_ascii`: sextet (0..63) → standard alphabet byte (`requires v < 64`) |
| `decode_sextet(b: u8) -> Option<u8>` | equals `ascii_to_sextet`: alphabet byte → sextet; `None` for non-alphabet |
| `encoded_len(n: usize) -> usize` | equals `EncodedLen n`: exact `((n + 2) / 3) * 4` padded length |
| `pack_triplet(b0, b1, b2) -> [usize; 4]` | equals `pack_triplet_spec`: exact 3-byte → 4 sextet mapping |
| `unpack_quad(v0, v1, v2, v3) -> [u8; 3]` | equals `unpack_quad_spec`: exact 4 sextet → 3-byte inverse |
| `encode(data: &[u8]) -> String` | `length ≡ EncodedLen` and every byte `≡ encode_byte_at` (RFC 4648 padded encode) |
| `decode(input: &[u8]) -> Result<Vec<u8>, Error>` | tag-exact rejection (`InvalidLength`/`InvalidCharacter`/`InvalidPadding`); `length ≡ decode_len_spec`; every byte `≡ decode_byte_at` |
| `decode_str(s: &str) -> Result<Vec<u8>, Error>` | same spec as `decode(s.as_bytes())` |

## Usage

RFC 4648 Section 4 test vectors (as in-crate `#[test]`s):

```rust
use base64::{encode, decode, decode_str, Error};

assert_eq!(encode(b""), "");
assert_eq!(encode(b"f"), "Zg==");
assert_eq!(encode(b"fo"), "Zm8=");
assert_eq!(encode(b"foo"), "Zm9v");
assert_eq!(encode(b"foobar"), "Zm9vYmFy");

// Round-trip all 256 byte values
let mut data: Vec<u8> = Vec::new();
for i in 0..256usize { data.push((i & 0xFF) as u8); }
let encoded = encode(&data);
assert_eq!(decode_str(&encoded), Ok(data));

// Exact error rejection
assert_eq!(decode(b"Zm9v!mFy"), Err(Error::InvalidCharacter));
assert_eq!(decode(b"Zm9==="), Err(Error::InvalidPadding));
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (7/7)
maraca audit                        # 8/8 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 10/10 tests passing
```

## License

Apache-2.0 — see [LICENSE](LICENSE).