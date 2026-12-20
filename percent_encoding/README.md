# percent_encoding

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `9/9` proof-level mutants killed = `100.0%`) AVX2 `u8x32` SIMD RFC 3986 percent-encoding and `application/x-www-form-urlencoded` codec for Rattle.

## Highlights

- **Exact RFC 3986 §2.3 & Form-URL Spec Compliance:** every public function (`is_unreserved`, `encoded_len`, `encode_into`, `encode`, `decode_into`, `decode`, `encode_form`, `decode_form`) is machine-checked in AnTT to be bit-for-bit identical to the formal recursive specs `pct_encode_list`, `pct_decode_list`, `form_encode_list`, `form_decode_list`.
- **Verified AVX2 `u8x32` Fast-Path:** `simd_all_unreserved` classifies 32-byte lanes (`simd_ge`/`simd_le`/`simd_eq` + `.all()`) and copies all-unreserved runs in a single vector store via `chunk_at_mut`, formally proved equivalent to byte-by-byte RFC 3986 encoding.
- **Total & Sound Decoding:** `decode`, `decode_into`, and `decode_form` return `None` iff the input contains a truncated or non-hex `%XX` escape, and `Some` with exact byte equality otherwise; zero `unsafe`, zero panics.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
percent_encoding = "0.2.0"
```

```rust
use percent_encoding::{encode, decode, encode_form, decode_form};

let encoded = encode(b"hello world/api?a=1&b=100%");
assert_eq!(encoded.as_slice(), b"hello%20world%2Fapi%3Fa%3D1%26b%3D100%25");
assert_eq!(decode(encoded.as_slice()).unwrap().as_slice(), b"hello world/api?a=1&b=100%");

let form = encode_form(b"a b+c");
assert_eq!(form.as_slice(), b"a+b%2Bc");
assert_eq!(decode_form(form.as_slice()).unwrap().as_slice(), b"a b+c");

// Malformed escapes are rejected
assert_eq!(decode(b"abc%2"), None);
assert_eq!(decode(b"abc%ZZ"), None);
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `is_unreserved(b: u8) -> bool` | equals `is_unreserved_byte`: exactly `A-Z`, `a-z`, `0-9`, `-`, `.`, `_`, `~` |
| `encoded_len(input) -> usize` | equals `pct_encoded_len`: exact encoded byte length (unreserved → 1 byte, else → 3) |
| `encode_into(input, dst) -> usize` | equals `pct_encode_list` written to `dst`; bytes written ≡ `pct_encoded_len`, `dst` tail preserved |
| `encode(input) -> Vec<u8>` | equals `pct_encode_list`: allocating RFC 3986 encoder, uppercase `%XX` hex |
| `decode_into(input, dst) -> Option<usize>` | `None` on truncated/non-hex `%XX`; else exact `pct_decode_list` prefix |
| `decode(input) -> Option<Vec<u8>>` | `None` iff malformed escape; else exact `pct_decode_list` |
| `encode_form(input) -> Vec<u8>` | equals `form_encode_list`: `' '` → `'+'`, other unreserved kept, else `%XX` |
| `decode_form(input) -> Option<Vec<u8>>` | equals `form_decode_list`: `'+'` → `' '`, `%XX` → byte, strict rejection |

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `9/9` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing |

## License

Apache-2.0 — see the workspace [LICENSE](../LICENSE).