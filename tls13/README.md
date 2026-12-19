# tls13

Pure-Rattle RFC 8446 TLS 1.3 client (`TLS_CHACHA20_POLY1305_SHA256` + `X25519` + full X.509 CA chain & ECDSA P-256/P-384 `CertificateVerify` verification).

Composes the formally verified `sha256`, `hmac`, `x25519`, `chacha20poly1305`, `ecdsa`, and `x509` seeds from `maraca.dev` directly over Rattle's `std::net::TcpStream` and `std::os::linux::getrandom`.

## Security Properties Verified on Every Connection

1. **Key exchange:** X25519 ephemeral Diffie-Hellman (with all-zero shared-secret rejection)
2. **AEAD encryption:** ChaCha20-Poly1305 with RFC 8446 per-record sequence nonce derivation
3. **Full X.509 CA chain validation:** Loads system root CAs (`/etc/ssl/certs/ca-certificates.crt`) and verifies every ECDSA P-256/P-384 signature from leaf up to a trusted root CA, plus `basicConstraints.cA` and RFC 6125 DNS SAN hostname matching
4. **TLS 1.3 `CertificateVerify` (`0x0f`):** Cryptographically verifies the server's ECDSA P-256 (`0x0403`) or P-384 (`0x0503`) signature over the SHA-256 handshake transcript using the verified leaf certificate's public key
5. **Server `Finished` (`0x14`):** Constant-time HMAC-SHA256 verification over the full handshake transcript
