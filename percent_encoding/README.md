# percent_encoding

Formally verified RFC 3986 percent-encoding and `application/x-www-form-urlencoded` codec with `u8x32` AVX2 SIMD bulk unreserved-byte copying.

| | |
|---|---|
| Verification | **100% `full_functional`** — every public function carries machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`); no `full_spec` value-level spec |
| Axioms / proof holes | **0 / 0** |
| Totality | every public function `#[total]` (memory-safe, panic-free) |
| Runtime | zero `unsafe`; SIMD all-unreserved fast path, branchless hex fallback |

## Install

```sh
maraca add percent_encoding
```

```toml
[dependencies]
percent_encoding = "0.1.1"
```

## Proven API

`IsUnreserved` (exact RFC 3986 §2.3 set: `A-Z a-z 0-9 - . _ ~`) and `MaxEncodedLen n = 3n` pinned in `specs/Lib.antt`.

| Function | Proven property |
|---|---|
| `is_unreserved(b) -> bool` | exact RFC 3986 unreserved predicate; `true` ⇒ byte ≤ 126, bytes `< 45` are `false` |
| `encoded_len(input) -> usize` | exact encoded output length; proven in `[input.len(), 3 × input.len()]` |
| `encode_into(input, dst) -> usize` | bytes written exactly `≡ encoded_len`; never exceeds `dst.len()`; SIMD bulk copy for all-unreserved blocks |
| `encode(input) -> Vec<u8>` | exact RFC 3986 percent-encoding of non-unreserved bytes; output length bounded `[len, 3·len]` |
| `decode_into(input, dst) -> Option<usize>` | `Some(n)` iff every `%XX` is valid hex and output fits `dst`; `n ≤ input.len()` |
| `decode(input) -> Option<Vec<u8>>` | exact decode; `None` on truncated (`abc%2`) or non-hex (`abc%ZZ`) escapes; `Some(v)` ⇒ `v.len() ≤ input.len()` |
| `encode_form(input) -> Vec<u8>` | `x-www-form-urlencoded`: space → `+`, `+` → `%2B`; length bounds as `encode` |
| `decode_form(input) -> Option<Vec<u8>>` | exact form inverse: `+` → space, `%XX` hex-decoded, `None` on malformed escapes |

## Usage

```rust
use percent_encoding::{decode, decode_form, encode, encode_form, is_unreserved};

assert!(is_unreserved(b'~') && is_unreserved(b'-'));
assert!(!is_unreserved(b' '));

let mixed = b"hello world/api?a=1&b=100%";
let enc = encode(mixed);
assert_eq!(enc.as_slice(), b"hello%20world%2Fapi%3Fa%3D1%26b%3D100%25");
assert_eq!(decode(enc.as_slice()).unwrap().as_slice(), mixed.as_slice());

// Form encoding: space -> '+', literal '+' -> '%2B'
let f = encode_form(b"a b+c");
assert_eq!(f.as_slice(), b"a+b%2Bc");
assert_eq!(decode_form(f.as_slice()).unwrap().as_slice(), b"a b+c");

// Malformed escapes rejected
assert_eq!(decode(b"abc%2"), None);   // truncated
assert_eq!(decode(b"abc%ZZ"), None);  // non-hex
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```