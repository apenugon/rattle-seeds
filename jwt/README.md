# jwt

Formally verified RFC 7519 / RFC 7515 HS256 JSON Web Token signer, constant-time verifier, strict unpadded RFC 4648 §5 Base64url codec, and exp/nbf claim checker. Composes verified `hmac ^0.4.0` and `sha256 ^0.4.0`; all 8 public functions `#[total]`, proved equal to the exact specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — dependency chain: `hmac` 14/14 + `sha256` 23/23 pub fns proved |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 1 test passed) |
| Proof mutation kill rate | **100%** (9/9 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; all functions `#[total]` |

## Install

```sh
maraca add jwt
```

```toml
[dependencies]
jwt = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `b64url_encode_sextet(s: u8) -> u8` | ≡ `b64url_enc_sextet`: exact RFC 4648 §5 URL-safe alphabet (`A–Z`, `a–z`, `0–9`, `-`, `_`) |
| `b64url_decode_byte(b: u8) -> Option<u8>` | ≡ `b64url_dec_char`: exact 6-bit sextet or `None` |
| `b64url_encode(bs: &[u8]) -> Vec<u8>` | ≡ `b64url_encode_spec`: strict unpadded Base64url encoding (3-byte triplets + proven tail) |
| `b64url_decode(bs: &[u8]) -> Option<Vec<u8>>` | ≡ `b64url_decode_spec`: exact strict inverse; `None` on invalid character |
| `split_jwt(token: &[u8]) -> Option<(usize, usize)>` | ≡ `split_jwt_spec`: exact 3-part JWS framing dot offsets; `None` unless exactly two dots |
| `sign_hs256(header_json, payload_json, secret) -> Vec<u8>` | ≡ `sign_hs256_spec`: compact `<b64url(header)>.<b64url(payload)>.<b64url(HMAC-SHA256)>` |
| `verify_hs256(token, secret) -> Option<(Vec<u8>, Vec<u8>)>` | ≡ `verify_hs256_spec`: strict framing, exact 32-byte signature, constant-time MAC compare (`hmac::ct_eq_32`); returns decoded header+payload only when authentic |
| `check_time_claims(now_sec, exp, nbf, leeway_sec) -> bool` | ≡ `check_time_claims_spec`: `now < exp + leeway` (if `exp`) and `nbf <= now + leeway` (if `nbf`) |

## Usage

```rust
use jwt::{check_time_claims, sign_hs256, verify_hs256};

// Official jwt.io / RFC 7519 HS256 vector
let header = b"{\"alg\":\"HS256\",\"typ\":\"JWT\"}";
let payload = b"{\"sub\":\"1234567890\",\"name\":\"John Doe\",\"iat\":1516239022}";
let secret = b"your-256-bit-secret";
let token = sign_hs256(header, payload, secret);
assert_eq!(token.as_slice(),
    b"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c");

let (hdr, pay) = verify_hs256(token.as_slice(), secret).unwrap();
assert_eq!(hdr.as_slice(), header);
assert_eq!(pay.as_slice(), payload);
assert!(verify_hs256(token.as_slice(), b"wrong-secret").is_none());

// exp is exclusive, nbf inclusive, with leeway
assert!(!check_time_claims(1000, Some(1000), None, 0));
assert!(check_time_claims(1000, Some(1000), None, 5));
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (8/8), 0 axioms, 0 holes, 9/9 mutants killed
maraca verify           # VERIFIED ✔ — 1 test passed, 0 proof holes
```