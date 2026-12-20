# rattle-hmac

RFC 2104 HMAC-SHA256 and RFC 5869 HKDF-SHA256 — including the RFC 8446 §7.1 TLS 1.3 key-schedule primitives — every public function functionally verified against zero axioms.

## Install

```sh
maraca add hmac
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `hmac_sha256` | `(key, data) -> [u8;32]` | `HashLen` (`n ≡ 32`) |
| `xor_ipad_byte` / `xor_opad_byte` | `(u8) -> u8` | `≡ xor_ipad` / `≡ xor_opad` (IPAD `0x36`, OPAD `0x5C`) |
| `ct_xor_byte` | `(u8, u8) -> u8` | constant-time XOR |
| `hkdf_extract` | `(salt, ikm) -> [u8;32]` | empty salt ⇒ 32 zero bytes |
| `hkdf_expand` | `(prk, info, len) -> Option<[u8]>` | `ValidHkdfLen` (`len ≤ 8160`) |
| `hkdf_label_len` | `(label_len, ctx_len) -> usize` | `≡ 2 + 1 + 6 + label_len + 1 + ctx_len` |
| `hkdf_expand_label` | TLS 1.3 labeled expand | auto `"tls13 "` prefix; label ≤ 249, ctx ≤ 255 |
| `derive_secret` | TLS 1.3 `Derive-Secret` | built on verified labeled expand |
| `hkdf_expand_label_32` / `hkdf_expand_label_12` | typed TLS outputs | `HashLen` (`n ≡ 32`) / `IvLen` (`n ≡ 12`) for IVs |
| `encode_u16_be` / `ct_diff_bytes` / `ct_eq_32` | wire/compare helpers | `be_u16_hi/lo`; `≡ ct_diff_fold`; `≡ ct_eq_spec` |

## Formal Verification Guarantees

- `specs/Lib.antt` pins `HashLen`, `IvLen`, `ValidHkdfLen`, the IPAD/OPAD constants, `xor_ipad/xor_opad`, `hkdf_label_len`, `be_u16_hi/be_u16_lo`, and the unfoldable `ct_diff_fold`.
- Constant-time comparison is proven, not assumed: `ct_eq_32 ≡ ct_eq_spec` via the folding relation.
- Test vectors: RFC 4231 (HMAC TC1/2/6), RFC 5869 A.1 (HKDF TC1), RFC 8448 (TLS 1.3 Early Secret).
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Version & Dependencies

Current version `0.4.0`. Exact `maraca.toml` dependency snippet:

```toml
[dependencies]
hmac = "^0.4.0"

[dependencies] # of hmac itself:
sha256 = "^0.4.0"
```

**Verified Together (2):** composes end-to-end on the 100% `full_spec` verified [`sha256`](https://maraca.dev/#/seed/sha256) (`^0.4.0`) seed — the hash core inherits its proofs.

## Performance & Implementation Highlights

- Built directly on the verified `sha256` seed — the hash core inherits its proofs.
- HKDF-Extract/Expand implemented with zero heap allocation on the hot path.
- TLS 1.3 labeled-Expand and `Derive-Secret` share one verified construction.

## Quick Usage

```rattle
let mac = hmac::hmac_sha256(&key, &msg);
let secret = hmac::hkdf_expand_label_32(&prk, "derived", &context);
```

## License

Apache-2.0