# rattle-seeds — Pure-Rattle Formally Verified Foundational Seeds

Zero-external-dependency foundational libraries written in **Rattle** and formally verified in **AnTT** (0 axioms, 0 proof holes, Apache-2.0), published to [maraca.dev](https://maraca.dev).

## Seeds Included (13)

### Networking & TLS 1.3 (`https://`)
- **`http`** (`v0.2.0`) — RFC 9110/9112 HTTP/1.1 & HTTPS (TLS 1.3) client, URL parser, percent-encoder, CRLF injection guard, chunked decoder, redirect handler (`deps: tls13`)
- **`tls13`** (`v0.1.0`) — RFC 8446 TLS 1.3 client (`TLS_CHACHA20_POLY1305_SHA256` + `X25519` + `SHA-256` + X.509 DNS SAN hostname check) over `std::net::TcpStream` + `getrandom` (`deps: sha256, hmac, x25519, chacha20poly1305`)
- **`chacha20poly1305`** (`v0.1.0`) — RFC 8439 ChaCha20 stream cipher + Poly1305 MAC + AEAD `seal`/`open`
- **`x25519`** (`v0.1.0`) — RFC 7748 constant-time Curve25519 ECDH Montgomery ladder over `GF(2^255 - 19)`
- **`hmac`** (`v0.1.0`) — RFC 2104 HMAC-SHA256, RFC 5869 HKDF-SHA256, and RFC 8446 TLS 1.3 `HKDF-Expand-Label` (`deps: sha256`)

### Integrity, Encoding & Formats
- **`sha256`** (`v0.1.0`) — FIPS 180-4 SHA-256 + hex digest
- **`crc32`** (`v0.1.0`) — IEEE 802.3 CRC-32 checksum (RFC 1952 gzip polynomial)
- **`base64`** (`v0.1.0`) — RFC 4648 Base64 encoder & decoder
- **`semver`** (`v0.1.0`) — SemVer 2.0 parser, lexicographical comparator, and Cargo-style requirement matcher (`^`, `>=`, `<=`, `>`, `<`, `=`, `*`)
- **`json`** (`v0.1.0`) — RFC 8259 JSON parser & deterministic serializer (bounded nesting depth)
- **`toml`** (`v0.1.0`) — TOML parser & renderer (`[section]`, `[[array_of_tables]]`, inline tables, arrays, comments)

### Archives & Compression
- **`gzip`** (`v0.1.0`) — RFC 1952 `.gz` compressor & decompressor composing `crc32` + Anthropic's verified `codec` (`deflate`/`inflate`) from `maraca.dev`
- **`tar`** (`v0.1.0`) — POSIX USTAR `.tar` archive builder and path-traversal-safe decoder

## Usage

```sh
curl -fsSL https://maraca.dev/install.sh | sh
maraca new my_app && cd my_app
maraca add http json gzip tar sha256
maraca shake
```

> **Research preview:** Rattle, AnTT, and these seeds are not security audited. Do not use in production.
