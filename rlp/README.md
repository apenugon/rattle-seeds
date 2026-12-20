# rlp

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `8/8` proof-level mutants killed = `100.0%`) Ethereum Yellow Paper Appendix B Recursive Length Prefix (RLP) encoder & strict canonical decoder for Rattle. Zero dependencies, zero `unsafe`.

## Highlights

- **Exact Yellow Paper Appendix B Specs:** every public function is `#[total]` and proved against `specs/Lib.antt` (`rlp_encode_u64_spec`, `rlp_decode_u64_spec`, `rlp_encode_bytes_spec`, `rlp_decode_bytes_spec`, `rlp_list_header_spec`, `rlp_encode_list_spec`) — encoders are canonical by proof, decoders reject every non-canonical form.
- **Strict Canonical Rejection:** the decoders prove two-sided equivalence: `Ok(v)` exactly when `rlp_decode_*_spec` yields `some v`, and a typed `RlpError` otherwise — no silent acceptance of `[0x00]`, `[0x81 0x7f]`, leading zeros, truncation, or trailing bytes.
- **Official Test Vectors:** the `"dog"`/`"cat"`/empty-list and u64 boundary vectors from the Yellow Paper run as unit tests.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
rlp = "0.1.0"
```

```rust
use rlp::{encode_u64, decode_u64, encode_bytes, decode_bytes, encode_list};

// Canonical integer encoding
assert_eq!(encode_u64(0).as_slice(), &[0x80]);
assert_eq!(encode_u64(15).as_slice(), &[0x0f]);
assert_eq!(encode_u64(1024).as_slice(), &[0x82, 0x04, 0x00]);

// Strict canonical decode
assert_eq!(decode_u64(&[0x81, 0x80]), Ok(128));
assert!(decode_u64(&[0x82, 0x00, 0x0f]).is_err()); // leading zero rejected

// Byte strings
assert_eq!(encode_bytes(b"").as_slice(), &[0x80]);
assert_eq!(encode_bytes(b"dog").as_slice(), &[0x83, b'd', b'o', b'g']);
assert_eq!(decode_bytes(&[0x83, b'd', b'o', b'g']).unwrap().as_slice(), b"dog");

// Lists: ["cat", "dog"]
let items: Vec<Vec<u8>> = vec![encode_bytes(b"cat"), encode_bytes(b"dog")];
assert_eq!(encode_list(&items).as_slice(),
           &[0xc8, 0x83, b'c', b'a', b't', 0x83, b'd', b'o', b'g']);
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `be_byte_len(v: u64) -> usize` | equals `be_len_spec`: exact minimal big-endian byte length (`0 -> 0`, `255 -> 1`, `256 -> 2`, …, `<= 8`) |
| `u64_be_bytes(v: u64) -> Vec<u8>` | equals `u64_be_spec`: minimal big-endian payload, no leading zeros, `length ≡ be_len_spec` |
| `encode_u64(v: u64) -> Vec<u8>` | equals `rlp_encode_u64_spec`: `0 -> [0x80]`; `v < 128 -> [v]`; else `[0x80+len] ‖ be_bytes` |
| `decode_u64(input) -> Result<u64, RlpError>` | two-sided equivalence to `rlp_decode_u64_spec`; typed `EmptyInput`/`Truncated`/`NonCanonicalSingleByte`/`NonCanonicalSize`/`LeadingZeroLength`/`TrailingBytes` |
| `encode_bytes(data) -> Vec<u8>` | equals `rlp_encode_bytes_spec`: single byte `< 0x80` inline; `len <= 55 -> [0x80+len] ‖ data`; `len >= 56 -> [0xb7+be_len] ‖ be_len ‖ data` |
| `decode_bytes(input) -> Result<Vec<u8>, RlpError>` | two-sided equivalence to `rlp_decode_bytes_spec` with the same strict rejection taxonomy |
| `encode_list_header(payload_len) -> Vec<u8>` | equals `rlp_list_header_spec`: `0..=55 -> [0xc0+len]`; `>= 56 -> [0xf7+be_len] ‖ be_len` |
| `encode_list(encoded_items) -> Vec<u8>` | equals `rlp_encode_list_spec`: header over `concat_items` of pre-encoded items |

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `8/8` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `6/6` passing (official Yellow Paper Appendix B vectors) |

## License

Apache-2.0 — see the workspace [LICENSE](../LICENSE).