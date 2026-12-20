# `rlp`

Fast, zero-dependency, **100% mathematically spec-verified (`8/8 full_spec`)** Ethereum Yellow Paper Appendix B Recursive Length Prefix (RLP) encoder and strict canonical decoder for Rattle.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public function is `#[total]` and proved **byte-for-byte identical** to the official Ethereum Yellow Paper Appendix B specification in `specs/Lib.antt`:

| Function | Machine-Checked Theorem |
|---|---|
| `be_byte_len` | `result ≡ be_len_spec v` (exact minimal big-endian byte width `0..=8`) |
| `u64_be_bytes` | `result ≡ u64_be_spec v` (exact zero-leading-byte big-endian encoding) |
| `encode_u64` | `result ≡ rlp_encode_u64_spec v` (`0 -> [0x80]`, `1..=127 -> [v]`, `>= 128 -> [0x80+len] ++ be_bytes`) |
| `decode_u64` | Exact two-sided `elim` against `rlp_decode_u64_spec` — rejects empty, `[0x00]`, `[0x81, <0x80]`, leading zeros, >8 bytes, truncation, trailing bytes, and list prefixes |
| `encode_bytes` | `result ≡ rlp_encode_bytes_spec data` (exact single-byte / short-string / long-string framing) |
| `decode_bytes` | Exact two-sided `elim` against `rlp_decode_bytes_spec` — enforces strict canonical minimality and zero trailing bytes |
| `encode_list_header` | `result ≡ rlp_list_header_spec payload_len` (`0xc0+len` / `0xf7+be_len`) |
| `encode_list` | `result ≡ rlp_encode_list_spec items` (exact header + item concatenation) |

## Usage

```toml
[dependencies]
rlp = "0.1.0"
```

```rust
use rlp::{encode_u64, decode_u64, encode_bytes, decode_bytes, encode_list};

assert_eq!(encode_bytes(b"dog").as_slice(), &[0x83, b'd', b'o', b'g']);
assert_eq!(decode_u64(&[0x82, 0x04, 0x00]), Ok(1024));
```

## License

Apache-2.0
