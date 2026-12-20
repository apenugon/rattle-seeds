# ecdsa

Formally verified NIST P-256 (SHA-256) and P-384 (SHA-384) ECDSA signature verification and ASN.1 DER parser in pure Rattle.

| | |
|---|---|
| Verification | **7/12 `full_spec`** — ASN.1 DER structure and pre-hash verification bounds proved; 5 functions one-way implication only |
| Axioms / proof holes | **0 / 0** |
| Dependencies | `sha256 v0.3.1`, `sha384 v0.3.1` (both `full_functional`) |

## Install

```sh
maraca add ecdsa
```

```toml
[dependencies]
ecdsa = "0.3.1"
sha256 = "^0.3.1"
sha384 = "^0.3.1"
```

## Proven API (`specs/Lib.antt`)

The ASN.1 DER signature parser (`parse_der_signature`) is bounds-constrained with one-sided elimination: accepts valid SEQUENCE of two INTEGERs, trivial `None` on invalid input. The verification functions (`verify_p256_prehash`, `verify_p256_der`, `verify_p384_prehash`, `verify_p384_der`) are all one-way implication (missing converse: only constrains when verification holds, not when it fails). Field arithmetic (`limb_add_carry`, `limb_sub_borrow`, `limb_mac`) and 384-bit multi-precision arithmetic (`u384_*`) are helper primitives.

| Function | Proven property |
|---|---|
| `parse_der_signature(der: &[u8]) -> Option<(&[u8], &[u8])>` | one-sided elim; DER ASN.1 SEQUENCE { r, s } structure |
| `verify_p256_prehash(pubkey, hash, r, s) -> bool` | one-way implication; P-256 ECDSA signature validation |
| `verify_p256_der(pubkey, msg, der_sig) -> bool` | one-way implication; P-256 SHA-256 DER verification |
| `verify_p384_prehash(pubkey, hash, r, s) -> bool` | one-way implication; P-384 ECDSA signature validation |
| `verify_p384_der(pubkey, msg, der_sig) -> bool` | one-way implication; P-384 SHA-384 DER verification |
| `limb_add_carry(a, b, cin) -> (u64, u64)` | (helper: 64-bit modular add with carry) |
| `limb_sub_borrow(a, b, bin) -> (u64, u64)` | (helper: 64-bit modular sub with borrow) |
| `limb_mac(acc, a, b, cin) -> (u64, u64)` | (helper: 64-bit multiply-accumulate) |
| `u384_add_carry(a, b) -> (U384, u64)` | (helper: 384-bit modular add) |
| `u384_sub_borrow(a, b) -> (U384, u64)` | (helper: 384-bit modular sub) |

## Usage

```rust
use ecdsa::{verify_p256_der, verify_p384_der, parse_der_signature};

// Verify P-256 ECDSA signature (SHA-256)
let pubkey = [0x04, /* ... 64-byte uncompressed point ... */];
let msg = b"hello world";
let der_sig = [0x30, 0x44, /* ... ASN.1 DER signature ... */];

assert!(verify_p256_der(&pubkey, msg, &der_sig));

// Verify P-384 ECDSA signature (SHA-384)
let pubkey384 = [0x04, /* ... 96-byte uncompressed point ... */];
let der_sig384 = [0x30, 0x66, /* ... ASN.1 DER signature ... */];

assert!(verify_p384_der(&pubkey384, msg, &der_sig384));

// Parse DER signature directly
let (r_bytes, s_bytes) = parse_der_signature(&der_sig).unwrap();
assert!(!r_bytes.is_empty());
assert!(!s_bytes.is_empty());
```

## Verify

```sh
maraca audit --level full_spec     # 7/12 full_spec, 0 axioms, 0 proof holes
```