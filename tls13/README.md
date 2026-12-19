# rattle-tls13

RFC 8446 TLS 1.3 client for `TLS_CHACHA20_POLY1305_SHA256` + X25519 over `TcpStream` — full system-CA certificate verification — every public function functionally verified against zero axioms.

## Install

```sh
maraca add tls13
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `Error` | `RandomFailed \| IoError \| UnexpectedEof \| InvalidRecord \| UnsupportedVersion \| UnsupportedCipherSuite \| MissingKeyShare \| InvalidKeyShare \| DecryptFailed \| BadHandshake \| HostnameMismatch \| CertVerifyFailed \| CaBundleMissing \| BadFinishedMac \| AlertReceived` | fallible handshake/IO |
| `TlsStream::connect` | `(host, port) -> Result<TlsStream, Error>` | full handshake + chain verify |
| `TlsStream::connect_with_ca_pem` | `(host, port, ca_pem)` | same, custom trust anchor |
| `TlsStream::write_all` / `read_to_end` | record-layer IO | `#[partial] #[never_panics] #[unconfined]` with ensures |
| `compute_record_nonce` | `(&[u8;12], u64) -> [u8;12]` | first 4 IV bytes preserved |
| `build_client_hello` | `(host, random, sid) -> Vec<u8>` | `≥ 79` bytes |
| `parse_server_hello` | `(&[u8]) -> Result<[u8;32], Error>` | selected-suite extraction |
| `dns_name_matches` | `(&[u8], &[u8]) -> bool` | RFC 6125; single-label `*.suffix` wildcard |
| `extract_cert_chain` / `extract_leaf_cert` | DER chain parsing | leaf extraction |
| `verify_certificate_verify` | signature check | `64×0x20 ‖ "TLS 1.3, server CertificateVerify\0" ‖ hash`; 0x0403 (P-256) / 0x0503 (P-384) |
| `unpad_inner_plaintext` | inner plaintext padding | strip verified padding |

## Formal Verification Guarantees

- Specs pin `MaxPlaintextLen` (`n ≤ 16384`) and `RecordHeaderLen` (`n ≡ 5`); handshake parsing, nonce computation, and hostname matching carry explicit ensures.
- Certificate ('0x0B') and CertificateVerify ('0x0F') are verified **before** Finished ('0x14'), whose MAC uses a constant-time HMAC compare.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Performance & Implementation Highlights

- Verified crypto stack: `chacha20poly1305` records, `x25519` key exchange, `ecdsa`/`x509` chain checks, `hmac`/`sha256`/`sha384` key schedule (`derive_secret`, `hkdf_expand_label_32/12`).
- System CA bundle discovery (`/etc/ssl/certs/ca-certificates.crt`, `ca-bundle.crt`, `/etc/pki/tls/certs/...`); ALPN `http/1.1`; middlebox-compatible ChangeCipherSpec skip; SNI omitted for IPv4 literals; 30 s timeouts; 16 KiB application-data records with per-record sequence nonces.

## Quick Usage

```rattle
let mut tls = tls13::TlsStream::connect("example.com", 443)?;
tls.write_all(request_bytes)?;
let mut body = Vec::new();
tls.read_to_end(&mut body)?;
```

## License

Apache-2.0