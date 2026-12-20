# percent_encoding

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `9/9` proof-level mutants killed = `100.0%`) AVX2 `u8x32` SIMD RFC 3986 percent-encoding and `application/x-www-form-urlencoded` codec for Rattle.

## Highlights

- **Exact RFC 3986 Section 2.3 & WHATWG Form Spec Compliance:** Every public function (`is_unreserved`, `encoded_len`, `encode_into`, `encode`, `decode_into`, `decode`, `encode_form`, `decode_form`) is machine-checked in AnTT to be bit-for-bit identical to the formal recursive specifications `pct_encode_list`, `pct_decode_list`, `form_encode_list`, and `form_decode_list`.
- **Verified AVX2 `u8x32` Fast-Path:** `simd_all_unreserved` uses 32-lane `u8x32` comparisons (`simd_ge`/`simd_le`/`simd_eq` + `.all()`) to copy all-unreserved 32-byte runs in a single vector store via `chunk_at_mut`, formally proved equivalent to byte-by-byte RFC 3986 encoding.
- **Zero-Panic Sound & Complete Decoding:** `decode`, `decode_into`, and `decode_form` return `None` if and only if the input contains a truncated or non-hex `%XX` escape sequence, and `Some` with exact byte equality otherwise.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
percent_encoding = "0.2.0"
```

```rust
use percent_encoding::{encode, decode, encode_into, encode_form, decode_form};

let encoded = encode(b"hello world/api?a=1&b=100%");
assert_eq!(encoded.as_slice(), b"hello%20world%2Fapi%3Fa%3D1%26b%3D100%25");
assert_eq!(decode(encoded.as_slice()).unwrap().as_slice(), b"hello world/api?a=1&b=100%");

let form = encode_form(b"a b+c");
assert_eq!(form.as_slice(), b"a+b%2Bc");
assert_eq!(decode_form(form.as_slice()).unwrap().as_slice(), b"a b+c");
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `9/9` mutants killed (`100.0%`) via `maraca shake --mutate` |
| Unit Tests | `1/1` passing |

## Benchmarks (`AMD Ryzen Threadripper PRO 9955WX`, x86_64 Linux)

| Benchmark | Time |
|---|---|
| `percent_is_unreserved` | `0.71 ns/op` |
| `percent_encode_form` | `29.08 ns/op` |
| `percent_decode_into` | `33.70 ns/op` |
| `percent_encode_into` | `42.41 ns/op` |
| `percent_decode` | `54.31 ns/op` |
| `percent_encode` | `58.11 ns/op` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
