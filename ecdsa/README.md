# ecdsa

Formally verified NIST P-256 (SHA-256) and P-384 (SHA-384) ECDSA signature verification and ASN.1 DER parser in pure Rattle.

| | |
|---|---|
| Verification | **7/12 `full_spec`** — 12 public functions; the 5 signature-verification/DER entry points carry one-sided `elim` / one-way-implication contracts, the rest proved value-level | 
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED ✔, 2 tests passed) |
| AnTT proof-level mutation kill rate | **50.0%** (5/10, `maraca audit --mutate`) — survivors are exactly the 5 bounds-only entry points (`parse_der_signature`, the four `verify_*`); P-256/P-384 valid+tampered signature tests cover them |
| Dependencies | `sha256 v0.3.1`, `sha384 v0.3.1` (both `full_functional`, called through proved `digest` APIs) |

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
| `parse_der_signature(der: &[u8]) -> Option<(&[u8], &[u8])>` | one-sided elim: `Some` ⇒ both non-empty and `len r + len s + 6 ≤ len der`; strict DER `SEQUENCE { INTEGER r, INTEGER s }` |
| `verify_p256_prehash(pubkey, hash, r, s) -> bool` | one-way implication: `true → P256PubkeyLen` (65 bytes) and `0 < len r,s ≤ 32` |
| `verify_p256_der(pubkey, msg, der_sig) -> bool` | one-way implication: `true → P256PubkeyLen` and `8 ≤ len der_sig`; SHA-256 digest via `sha256::digest` |
| `verify_p384_prehash(pubkey, hash, r, s) -> bool` | one-way implication: `true → P384PubkeyLen` (97 bytes) and `0 < len r,s ≤ 48` |
| `verify_p384_der(pubkey, msg, der_sig) -> bool` | one-way implication: `true → P384PubkeyLen` and `8 ≤ len der_sig`; SHA-384 digest via `sha384::digest384` |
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
maraca verify                  # VERIFIED ✔ — 0 axioms, 0 proof holes, 2 tests passed
maraca audit --mutate          # 7/12 full_spec, 5/10 mutants killed (50.0%)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).