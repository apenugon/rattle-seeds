# jwt

**100% mathematically spec-verified** RFC 7519 JSON Web Tokens with the HS256 algorithm: unpadded base64url, constant-time signature comparison, claim time checks:

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Verified Together | `hmac` + `sha256` (both also 100% `full_spec`) — the HS256 MAC is the proved HMAC-SHA256 |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add jwt
```

```toml
[dependencies]
jwt = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Error taxonomy pinned exactly: `MalformedToken`, `InvalidBase64`, `InvalidHeader`, `UnsupportedAlgorithm`, `InvalidSignature`, `Expired`, `NotYetValid`.

| Function | Proven property |
|---|---|
| `base64url_encode_nopad(input) -> Vec<u8>` | equals `b64url_encode_spec`: exact RFC 4648 §5 URL-safe alphabet, unpadded |
| `base64url_decode_nopad(input) -> Result<Vec<u8>, JwtError>` | two-sided — `Ok` output equals `b64url_decode_spec`; rejects `=`, `+`, `/`, length ≡ 1 (mod 4), and non-canonical trailing bits |
| `split_jwt_parts(token) -> Result<(&[u8]; 3), JwtError>` | two-sided — exactly 3 non-empty, dot-free segments or `MalformedToken` |
| `ct_eq_bytes(a, b) -> bool` | equals list equality — constant-time, no data-dependent early exit |
| `sign_hs256(header, payload, secret) -> Vec<u8>` | proved output layout: `b64url(header) + "." + b64url(payload) + "." + HMAC-SHA256 tag` with exact byte length |
| `verify_hs256(token, secret) -> Result<Vec<u8>, JwtError>` | `Ok(payload)` payload is the two-sided-proved base64url decode; every failure class is proven exact; `alg: none` rejected as `UnsupportedAlgorithm` |
| `check_exp_nbf(now, exp, nbf, leeway) -> Result<(), JwtError>` | two-sided — saturating, overflow-safe `exp`/`nbf` window check (`Expired` / `NotYetValid` iff out of window) |

## Usage

```rust
use jwt::{base64url_encode_nopad, check_exp_nbf, sign_hs256, verify_hs256, JwtError};

// RFC 4648 base64url vectors
assert_eq!(base64url_encode_nopad(b"f").as_slice(), b"Zg");
assert_eq!(base64url_encode_nopad(b"\xfb\xff\xfe").as_slice(), b"-__-");

// Sign and verify a real token (HS256 over the proved HMAC-SHA256)
let header = b"{\"alg\":\"HS256\",\"typ\":\"JWT\"}";
let payload = b"{\"sub\":\"1234567890\",\"name\":\"John Doe\"}";
let secret = b"secret";
let token = sign_hs256(header, payload, secret);
assert_eq!(verify_hs256(&token, secret).unwrap().as_slice(), payload);
assert_eq!(verify_hs256(&token, b"wrong-secret"), Err(JwtError::InvalidSignature));

// Expiry / not-before windows with leeway
assert_eq!(check_exp_nbf(1000, Some(2000), None, 0), Ok(()));
assert_eq!(check_exp_nbf(2000, Some(2000), None, 0), Err(JwtError::Expired));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```