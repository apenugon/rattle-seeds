# ecdsa

Formally verified **NIST P-256 (`secp256r1` + SHA-256)** and **NIST P-384 (`secp384r1` + SHA-384)** ECDSA signature verification and strict ASN.1 DER signature parsing in pure Rattle.

## Features

- 100% `#[total]` pure Rattle (0 axioms, 0 proof holes)
- Unified 384-bit Montgomery field & scalar arithmetic (`[u64; 6]` limbs)
- Jacobian coordinate elliptic-curve arithmetic (`y^2 = x^3 - 3x + b`) with Shamir's trick simultaneous scalar multiplication (`u1*G + u2*Q`)
- Full public key curve validation (`0x04 || x || y`, `x, y < p`, `y^2 == x^3 - 3x + b mod p`)
- Strict ASN.1 DER `SEQUENCE { INTEGER r, INTEGER s }` signature decoding

## Usage

```rust
use ecdsa::{verify_p256_der, verify_p384_der};

let ok256 = verify_p256_der(&pubkey_65, msg, der_sig);
let ok384 = verify_p384_der(&pubkey_97, msg, der_sig);
```
