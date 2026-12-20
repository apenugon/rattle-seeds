# jwt

Formally verified RFC 7519 / RFC 7515 HS256 JSON Web Token signer, constant-time verifier, strict unpadded RFC 4648 §5 Base64url codec, and `exp`/`nbf` claim checker.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Verified Together (3) | composes `hmac ^0.4.0` + `sha256 ^0.4.0`; the HS256 MAC is the proved HMAC-SHA256 over the FIPS 180-4 SHA-256 rounds |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add jwt
```

```toml
[dependencies]
jwt = "0.2.0"
hmac = "^0.4.0"
```

## Proven API (`specs/Lib.antt`, composing `hmac_sha256`)

Base64url alphabet pinned exactly: `A–Z a–z 0–9 - _` with no padding; strict decoder rejects non-alphabet chars, `len % 4 == 1`, and non-canonical trailing bits.

| Function | Proven property |
|---|---|
| `b64url_encode_sextet(s) -> u8` | equals `b64url_enc_sextet`: exact 6-bit → URL-safe ASCII map |
| `b64url_decode_byte(b) -> Option<u8>` | equals `b64url_dec_char`: exact inverse on the base64url alphabet |
| `b64url_encode(bs) -> Vec<u8>` | equals `b64url_encode_spec`: exact RFC 4648 §5 unpadded encoder |
| `b64url_decode(bs) -> Option<Vec<u8>>` | equals `b64url_decode_spec`: two-sided — rejects `len % 4 == 1`, non-alphabet bytes, and non-zero trailing pad bits |
| `split_jwt(token) -> Option<(usize, usize)>` | equals `split_jwt_spec`: `Some((d1, d2))` iff exactly three non-empty dot-separated segments, no 3rd `.` |
| `sign_hs256(header_json, payload_json, secret) -> Vec<u8>` | equals `sign_hs256_spec`: compact `b64url(header) . b64url(payload) . b64url(HMAC-SHA256)` layout |
| `verify_hs256(token, secret) -> Option<(Vec<u8>, Vec<u8>)>` | equals `verify_hs256_spec`: strict 3-part framing, strict base64url sig decode (exactly 32 bytes), constant-time HMAC compare; `Some((header, payload))` iff authentic |
| `check_time_claims(now_sec, exp, nbf, leeway_sec) -> bool` | equals `check_time_claims_spec`: exact `exp` (exclusive) and `nbf` (inclusive) window with clock-skew leeway |

## Usage

```rust
use jwt::{b64url_encode, b64url_decode, sign_hs256, verify_hs256,
          check_time_claims, split_jwt};

// RFC 4648 §5 base64url vectors
assert_eq!(b64url_encode(b"f").as_slice(), b"Zg");
assert_eq!(b64url_encode(b"\xfb\xff\xfe").as_slice(), b"-__-");
assert_eq!(b64url_decode(b"-__-").unwrap(), vec![0xfb, 0xff, 0xfe]);

// Sign & verify a real token (HS256 over the proved HMAC-SHA256)
let header  = b"{\"alg\":\"HS256\",\"typ\":\"JWT\"}";
let payload = b"{\"sub\":\"1234567890\",\"name\":\"John Doe\",\"iat\":1516239022}";
let secret  = b"your-256-bit-secret";
let token = sign_hs256(header, payload, secret);

// jwt.io / RFC 7519 standard HS256 vector
assert_eq!(token.as_slice(),
    b"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.\
      eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.\
      SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c");

let (dec_hdr, dec_pay) = verify_hs256(token.as_slice(), secret).unwrap();
assert_eq!(dec_hdr.as_slice(), header.as_slice());
assert_eq!(dec_pay.as_slice(), payload.as_slice());
assert!(verify_hs256(token.as_slice(), b"wrong-secret").is_none());

// exp/nbf with leeway
assert!(check_time_claims(1000, Some(1001), Some(999), 0));
assert!(!check_time_claims(1000, Some(1000), None, 0));    // exp is exclusive
assert!(check_time_claims(1000, Some(1000), None, 5));     // within leeway
assert!(!check_time_claims(1000, None, Some(1010), 5));    // not yet valid
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```