# tls13 — Pure-Rattle RFC 8446 TLS 1.3 Client

Zero-external-dependency TLS 1.3 (`TLS_CHACHA20_POLY1305_SHA256` + `X25519` + `SHA-256`) client built by composing four formally verified `maraca.dev` cryptographic seeds (`sha256`, `hmac`, `x25519`, `chacha20poly1305`) over Rattle's `std::net::TcpStream` and `std::os::linux::getrandom`.

## Security Notice (Research Preview)
- Verifies full cryptographic handshake transcript integrity (`Finished` HMAC-SHA256), constant-time Poly1305 AEAD tags on every record, low-order X25519 key rejection, and leaf X.509 DER Subject Alternative Name (`dNSName` / wildcard) hostname matching.
- Full root CA signature chain verification (ECDSA P-256 / RSA-PSS against system trust store) is planned for v0.2.0. Do not use in production.
