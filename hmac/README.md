# hmac — Verified HMAC-SHA256 & HKDF-SHA256

Pure-Rattle, `#![total]`, zero-panic implementation of:
- RFC 2104 **HMAC-SHA256** (`hmac_sha256`, constant-time `ct_eq_32`)
- RFC 5869 **HKDF-SHA256** (`hkdf_extract`, `hkdf_expand`)
- RFC 8446 Section 7.1 **TLS 1.3 key schedule helpers** (`hkdf_expand_label`, `derive_secret`)

Built directly on top of the verified `sha256` seed from `maraca.dev`.
