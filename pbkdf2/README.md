# pbkdf2

Formally verified RFC 8018 / RFC 2898 PBKDF2-HMAC-SHA256 key derivation and constant-time password verification, checked end-to-end against official RFC test vectors.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function (6/6) proved bit-for-bit equal to the RFC 8018 §5.2 spec in `specs/Lib.antt` |
| Verified Together (3) | composes `hmac ^0.4.0` + `sha256 ^0.4.0`; machine-checked chain from FIPS 180-4 SHA-256 rounds through RFC 2104 HMAC to PBKDF2 |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`, zero panics (`#[total]`) |

## Install

```sh
maraca add pbkdf2
```

```toml
[dependencies]
pbkdf2 = "0.1.0"
hmac = "^0.4.0"
sha256 = "^0.4.0"
```

## Proven API (`specs/Lib.antt`, composing `hmac_sha256_spec` + `sha256_spec`)

| Function | Proven property |
|---|---|
| `encode_be_u32(v)` | equals `be_u32_spec`: exact RFC 8018 `INT_32_BE` big-endian block counter |
| `xor_block_32(dst, src)` | equals `xor32_spec`: exact byte-wise XOR of a 32-byte block |
| `pbkdf2_f(password, salt, iters, block_index)` | equals `pbkdf2_f_spec`: exact RFC 8018 §5.2 `F(Password, Salt, c, i)` — `c` HMAC iterations chained on `U₁ ⊕ U₂ ⊕ …` |
| `pbkdf2_hmac_sha256(pw, salt, c, dk_len)` | equals spec: `None` iff `c = 0 ∨ dk_len = 0 ∨ dk_len > 8192`; `Ok` bytes are the exact concatenated truncated block stream |
| `pbkdf2_hmac_sha256_32(pw, salt, c)` | equals `pbkdf2_32_spec`: exact zero-allocation 32-byte derived key, `None` iff `c = 0` |
| `verify_pbkdf2_32(pw, salt, c, expected)` | equals spec: constant-time `true` iff re-derived key matches; `false` iff `c = 0` |

## Usage

Official RFC 6070-style PBKDF2-HMAC-SHA256 vectors (password `"password"`, salt `"salt"`):

```rust
use pbkdf2::{pbkdf2_hmac_sha256, pbkdf2_hmac_sha256_32, verify_pbkdf2_32};

// c = 1: 120fb6cffcf8b32c43e7225256c4f837a86548c92ccc35480805987cb70be17b
let dk = pbkdf2_hmac_sha256_32(b"password", b"salt", 1).unwrap();
assert_eq!(dk[0], 0x12);
assert_eq!(dk[1], 0x0f);
assert!(verify_pbkdf2_32(b"password", b"salt", 1, &dk));
assert!(!verify_pbkdf2_32(b"wrong", b"salt", 1, &dk));

// Multi-block derivation (dkLen = 40, c = 4096): 348c89dbc…
let dk40 = pbkdf2_hmac_sha256(b"passwordPASSWORDpassword",
    b"saltSALTsaltSALTsaltSALTsaltSALTsalt", 4096, 40).unwrap();
assert_eq!(dk40.len(), 40);

assert!(pbkdf2_hmac_sha256(b"p", b"s", 0, 32).is_none());      // c = 0 rejected
assert!(pbkdf2_hmac_sha256(b"p", b"s", 1, 8193).is_none());    // dk_len > 8192 rejected
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```