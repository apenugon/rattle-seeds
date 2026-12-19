# x509

Formally verified X.509 v3 certificate parser, PEM trust-store loader, RFC 6125 DNS SAN hostname matcher, and cryptographic ECDSA P-256 / P-384 certificate chain verifier in pure Rattle.

## Features

- 100% `#[total]` pure Rattle (0 axioms, 0 proof holes)
- Strict ASN.1 DER TLV parser with bounded slice advancement
- Extracts raw `tbsCertificate`, `signatureAlgorithm`, `signatureValue`, `issuer`, `subject`, `subjectPublicKeyInfo` (P-256 & P-384 uncompressed EC points), `basicConstraints` (`cA`), and `subjectAltName` (`dNSName`)
- Parses multi-certificate PEM bundles (e.g. `/etc/ssl/certs/ca-certificates.crt`) via verified `base64`
- Cryptographic chain verification up to a trusted root CA via verified `ecdsa`
- Case-insensitive exact & single-label wildcard (`*.example.com`) hostname matching

## Usage

```rust
use x509::verify_chain;

let leaf = verify_chain(&cert_chain_ders, &ca_bundle_pem, "maraca.dev")?;
```
