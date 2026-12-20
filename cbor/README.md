# `cbor`

Fast, zero-dependency, **100% mathematically spec-verified (`13/13 full_spec`)** RFC 8949 Concise Binary Object Representation (CBOR) deterministic encoder & strict §4.2.1 canonical decoder for Rattle.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public function is `#[total]` and proved **byte-for-byte identical** to the official RFC 8949 specification in `specs/Lib.antt`:

| Function | Machine-Checked Theorem |
|---|---|
| `encode_head` | `result ≡ cbor_head_spec major arg` (shortest-form §4.2.1 encoding) |
| `decode_head` | Exact two-sided `elim` against `cbor_decode_head_spec` — rejects truncation, reserved `ai` `28..=31`, and all non-shortest integer encodings |
| `encode_uint`, `encode_negint` | `result ≡ cbor_head_spec 0 v` / `cbor_head_spec 1 n` |
| `encode_bool`, `encode_null` | Exact `0xf4`/`0xf5` and `0xf6` simple values |
| `encode_bytes`, `encode_text` | Exact `cbor_head_spec 2/3 (length s) ++ s` |
| `encode_array_header`, `encode_map_header` | Exact `cbor_head_spec 4 len` / `cbor_head_spec 5 pairs` |
| `decode_uint`, `decode_bool`, `decode_bytes` | Exact two-sided `elim` against `cbor_decode_*_spec` |

## Usage

```toml
[dependencies]
cbor = "0.1.0"
```

```rust
use cbor::{encode_uint, decode_uint, encode_text};

assert_eq!(encode_uint(1000).as_slice(), &[0x19, 0x03, 0xe8]);
assert_eq!(decode_uint(&[0x19, 0x03, 0xe8]), Ok((1000, 3)));
assert_eq!(encode_text("IETF").as_slice(), &[0x64, b'I', b'E', b'T', b'F']);
```

## License

Apache-2.0
