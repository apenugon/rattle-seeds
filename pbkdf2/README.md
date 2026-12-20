# pbkdf2

**100% mathematically spec-verified** RFC 2898 / RFC 8018 Section 5.2 **PBKDF2-HMAC-SHA256** key derivation function for Rattle, composed end-to-end on verified `hmac` (`^0.4.0`) and `sha256` (`^0.4.0`).

- **7/7 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the RFC 8018 mathematical specification in `specs/Lib.antt`
- **Verified Together (3):** `pbkdf2` → `hmac ^0.4.0` → `sha256 ^0.4.0` (0 axioms, 0 proof holes, zero `unsafe`)
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`)
- Verified against official RFC 6070 / RFC 7914 PBKDF2-HMAC-SHA256 test vectors (`c = 1`, `c = 2`, `c = 4096`, multi-block `dkLen = 40` / `64`, embedded NUL bytes)

## Usage

```toml
[dependencies]
pbkdf2 = "0.1.0"
```

```rust
use pbkdf2::{pbkdf2_hmac_sha256_32, pbkdf2_hmac_sha256_64, pbkdf2_hmac_sha256, pbkdf2_verify_32};

let key32 = pbkdf2_hmac_sha256_32(b"password", b"salt", 4096).unwrap();
assert!(pbkdf2_verify_32(b"password", b"salt", 4096, &key32));

let seed64 = pbkdf2_hmac_sha256_64(b"password", b"salt", 1).unwrap();
let key40 = pbkdf2_hmac_sha256(b"passwordPASSWORDpassword", b"saltSALTsaltSALTsaltSALTsaltSALTsalt", 4096, 40).unwrap();
```
