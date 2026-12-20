# pbkdf2

**100% mathematically spec-verified** (`6/6 full_spec`, `0` axioms, `0` holes, `7/7` proof-level mutants killed = `100.0%`) RFC 8018 §5.2 / RFC 2898 PBKDF2-HMAC-SHA256 key derivation and constant-time password verification for Rattle.

## Highlights

- **Verified Together (3):** composes `hmac ^0.4.0` (14/14 proved) and `sha256 ^0.4.0` (23/23 proved), chaining machine-checked AnTT proofs from FIPS 180-4 SHA-256 rounds through RFC 2104 HMAC-SHA256 all the way to PBKDF2 — every public function equals its exact RFC value-level spec.
- **Exact RFC 8018 §5.2 Specs:** `specs/Lib.antt` pins the big-endian block counter `be_u32_spec`, the 32-byte XOR accumulator `xor32_spec`, the iterative PRF chain `pbkdf2_rounds_go`, and the multi-block derivation `pbkdf2_hmac_sha256_spec` — checked end-to-end against the official RFC test vectors.
- **Zero-`unsafe`, zero-allocation core:** every function is `#[total]`; the 32-byte fast path returns a fixed `[u8; 32]` and verification uses constant-time `ct_eq_32`.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
pbkdf2 = "0.1.0"
```

```rust
use pbkdf2::{pbkdf2_hmac_sha256, pbkdf2_hmac_sha256_32, verify_pbkdf2_32};

// RFC 8018 vector: c=1, dkLen=32
let dk = pbkdf2_hmac_sha256_32(b"password", b"salt", 1).unwrap();
assert_eq!(dk[0], 0x12);
assert!(verify_pbkdf2_32(b"password", b"salt", 1, &dk));
assert!(!verify_pbkdf2_32(b"wrong", b"salt", 1, &dk));

// Multi-block derivation (dkLen=40), c=4096
let dk40 = pbkdf2_hmac_sha256(b"passwordPASSWORDpassword",
                              b"saltSALTsaltSALTsaltSALTsaltSALTsalt",
                              4096, 40).unwrap();
assert_eq!(dk40.len(), 40);

// Invalid parameters return None / false
assert_eq!(pbkdf2_hmac_sha256(b"p", b"s", 0, 32), None);
assert_eq!(pbkdf2_hmac_sha256(b"p", b"s", 1, 8193), None);
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `encode_be_u32(v: u32) -> [u8; 4]` | equals `be_u32_spec`: exact RFC 8018 big-endian `INT_32_BE(v)` block counter |
| `xor_block_32(dst, src)` | element-wise 32-byte XOR update, equals `xor32_spec` |
| `pbkdf2_f(password, salt, iterations, block_index) -> [u8; 32]` | equals `pbkdf2_f_spec`: `U_1 = HMAC(P, S ‖ INT_32_BE(i))`, `U_k = HMAC(P, U_{k-1})`, result `U_1 ^ … ^ U_c` (requires `1 ≤ iterations`) |
| `pbkdf2_hmac_sha256(password, salt, iterations, dk_len) -> Option<Vec<u8>>` | equals `pbkdf2_hmac_sha256_spec`: `None` iff `iterations == 0`, `dk_len == 0`, or `dk_len > 8192`; else exact truncated multi-block derivation |
| `pbkdf2_hmac_sha256_32(password, salt, iterations) -> Option<[u8; 32]>` | equals `pbkdf2_32_spec`: zero-allocation single-block 256-bit key |
| `verify_pbkdf2_32(password, salt, iterations, expected) -> bool` | equals `verify_pbkdf2_32_spec`: constant-time comparison against the derived block |

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`6/6` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `7/7` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing (official RFC 8018 test vectors) |

## License

Apache-2.0 — see the workspace [LICENSE](../LICENSE).