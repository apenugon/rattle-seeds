# chacha20poly1305 — Verified RFC 8439 ChaCha20-Poly1305 AEAD

Pure-Rattle, `#![total]`, constant-time RFC 8439 ChaCha20 stream cipher, Poly1305 authenticator (5x26-bit limbs mod `2^130 - 5`), and AEAD `seal` / `open`. Verified against RFC 8439 Section 2.5.2 and Section 2.8.2 test vectors.
