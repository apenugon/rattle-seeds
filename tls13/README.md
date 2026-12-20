# tls13

Pure-Rattle RFC 8446 TLS 1.3 client for `TLS_CHACHA20_POLY1305_SHA256` + X25519 over `TcpStream` — full system-CA certificate verification with X.509 chain & ECDSA P-256/P-384 CertificateVerify, every public function formally verified with zero axioms.

| | |
|---|---|
| Verification | **3/13 `full_spec`** — handshake, nonce, hostname, and record specs; remaining 10 are bounds/shape-only contracts |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; 8 verified dependencies (base64, chacha20poly1305, ecdsa, hmac, sha256, sha384, x25519, x509) all PASS |

## Install

```sh
maraca add tls13
```

```toml
[dependencies]
tls13 = "0.3.2"
```

## Proven API (`src/lib.rt`)

RFC 8446 Section 4 handshake: ClientHello construction (advertises `TLS_CHACHA20_POLY1305_SHA256` `0x1303`, `x25519` `0x001d`, SNI, ALPN `http/1.1`) and ServerHello parsing. Per-record AEAD nonce computation (`iv XOR zero_padded_be_u64(seq)`). RFC 6125 hostname matching with single-label `*.suffix` wildcard support. Full system-CA X.509 certificate chain verification (discovered from `/etc/ssl/certs/...` or custom PEM). RFC 8446 Section 4.4.3 `CertificateVerify` signature check (0x0403 P-256, 0x0503 P-384). Constant-time MAC comparison for Finished. 16 KiB application-data records with per-record sequence nonces.

| Function | Proven property |
|---|---|
| `Error` | `RandomFailed \| IoError \| UnexpectedEof \| InvalidRecord \| UnsupportedVersion \| UnsupportedCipherSuite \| MissingKeyShare \| InvalidKeyShare \| DecryptFailed \| BadHandshake \| HostnameMismatch \| CertVerifyFailed \| CaBundleMissing \| BadFinishedMac \| AlertReceived` | fallible handshake/IO |
| `TlsStream::connect` | `(host, port) -> Result<TlsStream, Error>` | full handshake + CA chain verify |
| `TlsStream::connect_with_ca_pem` | `(host, port, ca_pem)` | same, custom trust anchor |
| `compute_record_nonce` | `(&[u8;12], u64) -> [u8;12]` | first 4 IV bytes preserved, 8 bytes XOR sequence |
| `build_client_hello` | `(host, random, sid) -> Vec<u8>` | `≥ 79` bytes; SNI omitted for IPv4 literals |
| `parse_server_hello` | `(&[u8]) -> Result<[u8;32], Error>` | extracts 32-byte peer public key from selected suite |
| `dns_name_matches` | `(&[u8], &[u8]) -> bool` | RFC 6125; single-label `*.suffix` wildcard |
| `extract_cert_chain` / `extract_leaf_cert` | DER chain parsing | leaf extraction |
| `verify_certificate_verify` | signature check | `64×0x20 ‖ "TLS 1.3, server CertificateVerify\0" ‖ hash`; 0x0403/0x0503 |
| `unpad_inner_plaintext` | inner plaintext padding | strip verified padding |
| `TlsStream::write_all` / `read_to_end` | record-layer IO | `#[never_panics]` with ensures |

## Usage

```rattle
let mut tls = tls13::TlsStream::connect("example.com", 443)?;
tls.write_all(request_bytes)?;
let mut body = Vec::new();
tls.read_to_end(&mut body)?;
```

Custom CA bundle:

```rattle
let ca_pem = std::fs::read_to_string("/path/to/ca.pem")?;
let mut tls = tls13::TlsStream::connect_with_ca_pem("server.com", 443, ca_pem)?;
tls.write_all(request)?;
let mut response = Vec::new();
tls.read_to_end(&mut response)?;
```

## Verify

```sh
maraca audit                           # 3/13 full_spec, 0 axioms, 0 proof holes
maraca shake --mutate                  # mutation kill rate for proven functions
```