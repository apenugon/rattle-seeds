# gzip — Verified RFC 1952 Gzip Compressor & Decompressor

Pure-Rattle RFC 1952 `.gz` framing built directly by composing two verified `maraca.dev` seeds:
- `crc32` (IEEE 802.3 CRC-32)
- `codec` (Anthropic's formally verified pure-Rattle DEFLATE compressor & decompressor)

Supports optional `FEXTRA`, `FNAME`, `FCOMMENT`, and `FHCRC` header fields on decode, and verifies both the CRC-32 checksum and ISIZE trailer.
