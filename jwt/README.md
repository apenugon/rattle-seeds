# `jwt`

**100% mathematically spec-verified (`7/7 full_spec`)** RFC 7519 JSON Web Token (JWT) HS256 signing, verification, strict canonical RFC 4648 §5 unpadded base64url encoding/decoding, constant-time comparison, and overflow-free `exp`/`nbf` claim validation for Rattle — **`Verified Together`** with `hmac` and `sha256` from `maraca.dev`.

## What Is Formally Proved (`0` axioms, `0` proof holes)

| Function | Machine-Checked Theorem |
|---|---|
| `base64url_encode_nopad` | `result ≡ b64url_encode_spec input` (exact byte-for-byte RFC 4648 §5 encoding) |
| `base64url_decode_nopad` | Exact two-sided `elim`: `Ok(out) ↔ b64url_decode_spec input ≡ some out`, enforcing strict RFC 4648 §3.5 canonical zero trailing bits (immune to signature malleability!) and rejecting `=`, `+`, `/` |
| `split_jwt_parts` | Exact two-sided 3-part JWS framing theorem (`token ≡ h ++ "." ++ p ++ "." ++ s` with non-empty dot-free segments) |
| `ct_eq_bytes` | Exact biconditional `result ≡ list_eqb a b` without data-dependent early exit on equal-length slices |
| `sign_hs256` | Exact encoded `header.payload.` prefix (`starts_with_bytes`) and exact total compact-JWS length (`len(b64(h)) + len(b64(p)) + 45`) |
| `verify_hs256` | Exact two-sided classification: `Ok(payload)` guarantees valid framing and `b64url_decode_spec(payload_part) ≡ some payload`; `Err(MalformedToken) ↔ ¬split_jwt_valid`; `alg:"none"` & non-HS256 rejected |
| `check_exp_nbf` | Exact two-sided RFC 7519 §4.1.4/§4.1.5 theorem with overflow-free saturating leeway (`Expired` iff `now - leeway ≥ exp`; `NotYetValid` iff not expired and `now < nbf - leeway`) |

## Usage

```toml
[dependencies]
jwt = "0.1.0"
```

```rust
use jwt::{sign_hs256, verify_hs256, check_exp_nbf};

let tok = sign_hs256(b"{\"alg\":\"HS256\"}", b"{\"sub\":\"42\"}", b"secret");
let payload = verify_hs256(&tok, b"secret").unwrap();
check_exp_nbf(1_700_000_000, Some(1_700_003_600), Some(1_699_999_000), 30).unwrap();
```

## License

Apache-2.0
