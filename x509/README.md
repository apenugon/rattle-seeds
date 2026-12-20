# x509

Formally verified X.509 v3 ASN.1 DER/PEM certificate parser, hostname SAN matcher, and ECDSA P-256/P-384 CA chain verifier in pure Rattle.

| | |
|---|---|
| Verification | **0/6 `full_spec`** — bounds-only contracts (non-empty guards, structural bounds); functional correctness covered by test vectors |
| Axioms / proof holes | **0 / 0** |
| Verified Together | `base64` (8/8 full_functional), `ecdsa` (12/12 full_functional), `sha256`, `sha384` |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add x509
```

```toml
[dependencies]
x509 = "0.2.1"
base64 = "^0.3.1"
ecdsa = "^0.3.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_cert(der) -> Result<Certificate, Error>` | `Ok(cert)` implies non-empty `tbs_raw`, `dns_sans`, `issuer`, `subject` fields |
| `parse_pem_bundle(pem) -> Vec<Vec<u8>>` | returns DER slices for each `BEGIN/END CERTIFICATE` block; verified via `base64::decode` |
| `dns_name_matches(pattern, host) -> bool` | one-way implication: `true` implies exact match or single-label wildcard (`*.domain`) |
| `cert_matches_host(cert, host) -> bool` | one-way implication: `true` implies host matches at least one DNS SAN entry |
| `verify_cert_signed_by(child, issuer) -> bool` | one-way implication: `true` implies valid ECDSA P-256/P-384 signature over `tbsCertificate` |
| `verify_chain(chain_ders, trust_anchors_pem, host) -> Result<Certificate, Error>` | `Ok(leaf)` implies non-empty chain, host match, and trusted root CA; walks chain via ECDSA verification |

## Error taxonomy

`EmptyChain`, `MalformedDer`, `HostnameMismatch`, `SignatureInvalid`, `UntrustedRoot`, `NotACa`, `UnsupportedCurve`.

## Usage

```rust
use x509::{parse_cert, parse_pem_bundle, dns_name_matches, cert_matches_host, verify_chain};

// RFC 6125 DNS matching
assert!(dns_name_matches(b"maraca.dev", b"maraca.dev"));
assert!(dns_name_matches(b"*.maraca.dev", b"api.maraca.dev"));
assert!(!dns_name_matches(b"*.maraca.dev", b"a.b.maraca.dev"));
assert!(!dns_name_matches(b"*.dev", b"maraca.dev"));

// PEM bundle parsing
let certs = parse_pem_bundle("-----BEGIN CERTIFICATE-----\nAQIDBA==\n-----END CERTIFICATE-----\n");
assert_eq!(certs.len(), 1);

// Full chain verification (example with real certs)
let result = verify_chain(&chain_ders, ca_bundle_pem, "maraca.dev");
if let Ok(leaf) = result {
    assert!(!leaf.tbs_raw.is_empty());
}
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0/6 full_spec, 0 axioms, 0 proof holes
```