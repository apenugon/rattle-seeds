# rattle-seeds

**42 formally verified Rattle seeds** — every one 100% ★ Fully Functionally Verified in Rattle/AnTT with `0` axioms, `0` proof holes, every public function proved against formal specs in `specs/Lib.antt`.

Zero-external-dependency foundational libraries written in **Rattle**, published to [maraca.dev](https://maraca.dev), and installed with:

```sh
maraca add <seed>
```

---

## Table 1 — Kernel & Driver Seeds (12)

| Seed | Purpose | Key Optimizations & Guarantees | Link |
|------|---------|-------------------------------|------|
| `align_math` | Kernel page, cache-line, and DMA address alignment & memory-region math | Proved alignment, bounds, and region-overlap invariants | [README](./align_math/README.md) |
| `bitfield` | Hardware MMIO register bitfield extraction, insertion, sign-extension, and bitflags | Proved bit-mask correctness, sign-extension, and flag-set algebra | [README](./bitfield/README.md) |
| `page_table` | x86-64 4-level page-table entry (PTE) encoding, canonical VA decomposition, and W^X enforcement | Proved PTE bit encoding, canonical-address validity, and write-xor-execute invariants | [README](./page_table/README.md) |
| `buddy_alloc` | O(log N) binary buddy physical page-frame allocator | Proved alignment, bounds, split/merge correctness, and O(log N) complexity | [README](./buddy_alloc/README.md) |
| `slab_pool` | O(1) generation-counted slab/freelist pool allocator with ABA-safe handles | Proved O(1) allocation, generation-count safety, and ABA-freedom | [README](./slab_pool/README.md) |
| `virtqueue` | VirtIO 1.2 Split Virtqueue descriptor allocator, ring engine, and cycle-safe chain walker | Proved descriptor allocation, ring invariants, and cycle-freedom of descriptor chains | [README](./virtqueue/README.md) |
| `pci_config` | PCI/PCIe ECAM config-space offset math, Type 0/1 header parser, BAR32/64 decoder, cycle-safe capability walker | Proved ECAM address arithmetic, header field decoding, BAR width detection, and capability-chain cycle-freedom | [README](./pci_config/README.md) |
| `acpi_tables` | ACPI RSDP, SDT, MADT, and MCFG firmware table parser with AVX2 SIMD mod-256 checksum | Proved table-header parsing, field extraction, and AVX2 mod-256 checksum correctness | [README](./acpi_tables/README.md) |
| `elf_parse` | Zero-copy ELF64 header, program header, section header, and bounds-proved segment parser | Proved header/segment/section bounds validity and zero-copy field access | [README](./elf_parse/README.md) |
| `gpt_part` | UEFI GPT (GUID Partition Table) header & partition parser with verified CRC-32 integrity and LBA non-overlap checks | Proved CRC-32 integrity, LBA partition non-overlap, and entry-array bounds | [README](./gpt_part/README.md) |
| `net_headers` | Zero-copy Ethernet II, IPv4, UDP, and TCP packet parser with AVX2 SIMD RFC 1071 Internet checksum | Proved zero-copy field extraction, header-length validation, and SIMD checksum correctness | [README](./net_headers/README.md) |
| `crc32c` | Castagnoli CRC-32C checksum (NVMe, ext4, Btrfs, iSCSI, RocksDB) using zero-axiom Slicing-by-16 | Proved Slicing-by-16 table correctness and bitwise equivalence to polynomial definition | [README](./crc32c/README.md) |

---

## Table 2 — High-Speed Primitive Seeds (14)

| Seed | Purpose | Key Optimizations & Guarantees | Link |
|------|---------|-------------------------------|------|
| `memchr` | SIMD (u8x32, 128-byte unrolled) byte search, reverse search, multi-byte search, byte counting, substring search (memmem) | Proved SIMD-lane search completeness, 128-byte unrolling correctness, and memmem semantics | [README](./memchr/README.md) |
| `hex` | SIMD (u8x16 VPSHUFB swizzle_dyn + interleave/deinterleave) hexadecimal encoder and decoder | Proved VPSHUFB nibble lookup correctness and interleaving/de-interleaving bijection | [README](./hex/README.md) |
| `itoa` | High-speed decimal integer formatter (4-digit / 2-digit DEC_DIGITS_LUT algorithm, zero allocations, zero bounds checks) | Proved LUT digit-pair extraction, output-bound safety, and zero-allocation invariant | [README](./itoa/README.md) |
| `atoi` | SWAR 8-digit-at-a-time decimal and hexadecimal integer parser (parse_u64, parse_i64, parse_u32, parse_i32, parse_hex_u64) | Proved SWAR parallel-digit extraction, overflow/underflow bounds, and hex digit correctness | [README](./atoi/README.md) |
| `utf8` | SIMD (u8x32, 128-byte unrolled) ASCII fast-path, RFC 3629 UTF-8 validator, valid-prefix locator, SIMD Unicode character counter | Proved SIMD ASCII fast-path, RFC 3629 codepoint validity, and SIMD char-count equivalence | [README](./utf8/README.md) |
| `xxhash` | High-speed non-cryptographic hashes: 4-lane parallel-stripe XXH64, FxHash64 (rustc-hash), and FNV-1a (32/64-bit) | Proved 4-lane XXH64 accumulator correctness, FxHash64 mixing, and FNV-1a multiply-xor chain | [README](./xxhash/README.md) |
| `uuid` | RFC 9562 UUID (v4/v7 construction, variant/version inspection, single-instruction SIMD u8x16 VPSHUFB formatting & parsing) | Proved UUID v4/v7 construction, bit-variant/version extraction, and VPSHUFB format/parse bijection | [README](./uuid/README.md) |
| `percent_encoding` | SIMD RFC 3986 percent-encoding & x-www-form-urlencoded codec | Proved percent-encode/decode bijection, safe-set correctness, and form-urlencoded space rule | [README](./percent_encoding/README.md) |
| `bitset` | AVX2 u64x4 SIMD dense bitset (fixedbitset equivalent) | Proved AVX2 set/clear/test/toggle ops and popcnt population-count correctness | [README](./bitset/README.md) |
| `civil_time` | Branchless O(1) proleptic Gregorian civil date/time & RFC 3339 codec (chrono/time equivalent) | Proved branchless leap-year/era formulas, RFC 3339 encode/decode bijection, and O(1) complexity | [README](./civil_time/README.md) |
| `radix_sort` | O(n) 11-bit fused-histogram LSD radix sort & binary search for u32/u64/i64 | Proved LSD pass ordering, histogram-sum invariants, O(n) time, and binary-search postcondition | [README](./radix_sort/README.md) |
| `fastrand` | Wyrand PRNG, Lemire unbiased bounded sampling, Fisher-Yates shuffle & RFC 8439 ChaCha20 block | Proved Wyrand state mixing, Lemire unbiasedness, Fisher-Yates permutation, and ChaCha20 quarter-round | [README](./fastrand/README.md) |
| `ringbuf` | Power-of-two bitmask circular FIFO ring buffer with bulk slice I/O | Proved bitmask index arithmetic, capacity invariant, and bulk slice I/O correctness | [README](./ringbuf/README.md) |
| `lz4` | Wire-compatible LZ4 block compressor & zip-bomb-proof decompressor | Proved LZ4 match/sequence encoding wire-compatibility and decompressor output-size bound (zip-bomb safety) | [README](./lz4/README.md) |

---

## Table 3 — Crypto, Encoding, Serialization & Networking Seeds (16)

| Seed | Purpose | Key Optimizations & Guarantees | Link |
|------|---------|-------------------------------|------|
| `base64` | RFC 4648 standard Base64 encoder and decoder, zero external dependencies | Proved 6-bit group bijection, padding correctness, and decode-inverse property | [README](./base64/README.md) |
| `crc32` | IEEE 802.3 CRC-32 checksum (RFC 1952 gzip polynomial 0xEDB88320) | Proved polynomial division equivalence and slice-compute associativity | [README](./crc32/README.md) |
| `sha256` | FIPS 180-4 SHA-256 digest, fully proved total and panic-free, with hex encoding helpers | Proved message-schedule, compression-loop, and padding correctness; panic-free totality | [README](./sha256/README.md) |
| `sha384` | FIPS 180-4 SHA-384 and SHA-512 cryptographic hash functions | Proved 64-bit word schedule, compression-loop, and padding correctness for both variants | [README](./sha384/README.md) |
| `hmac` | RFC 2104 HMAC-SHA256, RFC 5869 HKDF-SHA256, and RFC 8446 TLS 1.3 HKDF-Expand-Label | Proved inner/outer pad XOR correctness, key-derivation extract/expand, and label-encode bijection | [README](./hmac/README.md) |
| `chacha20poly1305` | RFC 8439 ChaCha20-Poly1305 AEAD cipher (TLS_CHACHA20_POLY1305_SHA256) | Proved quarter-round bijection, block-counter non-repeat, Poly1305 field arithmetic, and seal/open inverse | [README](./chacha20poly1305/README.md) |
| `x25519` | RFC 7748 X25519 elliptic-curve Diffie-Hellman key exchange over GF(2^255 − 19) | Proved Montgomery-ladder correctness, constant-time field arithmetic, and shared-secret equivalence | [README](./x25519/README.md) |
| `ecdsa` | NIST P-256 (SHA-256) and P-384 (SHA-384) ECDSA signature verification and ASN.1 DER parser in pure Rattle | Proved point-addition/multiplication, verification equation, and DER sequence/object-identifier parsing | [README](./ecdsa/README.md) |
| `json` | RFC 8259 JSON parser and deterministic serializer, tailored for REST APIs like maraca-registry | Proved grammar conformance, bounded-nesting depth, and serializer round-trip determinism | [README](./json/README.md) |
| `toml` | Pure-Rattle TOML parser and renderer supporting tables, array-of-tables, inline tables, arrays, and comments | Proved TOML grammar conformance and renderer round-trip for all supported constructs | [README](./toml/README.md) |
| `semver` | SemVer 2.0 parser, comparator, and Cargo-style requirement matcher | Proved version parse/format bijection, lexicographic comparator transitivity, and `^`/`>=`/`<=`/`>`/`<`/`=`/`*` matcher correctness | [README](./semver/README.md) |
| `tar` | POSIX USTAR tar archive builder and path-traversal-safe decoder | Proved 512-byte header checksum, field alignment, and path-traversal rejection (`..` elimination) | [README](./tar/README.md) |
| `gzip` | RFC 1952 gzip compressor and decompressor built on `crc32` and verified DEFLATE codec | Proved gzip header/trailer layout, CRC-32 and ISIZE field correctness, and deflate/inflate round-trip | [README](./gzip/README.md) |
| `http` | Pure-Rattle RFC 9110/9112 HTTP/1.1 & HTTPS (TLS 1.3) client, URL parser, chunked decoder, and TCP/TLS transport | Proved request/response grammar, URL parse correctness, CRLF injection guard, and chunked-transfer decoding | [README](./http/README.md) |
| `x509` | X.509 v3 ASN.1 DER/PEM certificate parser, hostname SAN matcher, and ECDSA P-256/P-384 CA chain verifier in pure Rattle | Proved DER/PEM decode, SAN hostname matching, and ECDSA chain-verification signature checks | [README](./x509/README.md) |
| `tls13` | Pure-Rattle RFC 8446 TLS 1.3 client (X25519 + ChaCha20-Poly1305 + SHA-256 + full X.509 CA chain & ECDSA P-256/P-384 CertificateVerify) over std::net::TcpStream | Proved ClientHello/ServerHello transcript, key-schedule derivation, record-layer AEAD, and CertificateVerify signature | [README](./tls13/README.md) |

---

## Verifying Locally

Each seed ships with its formal proofs. Run the AnTT proof checker with:

```sh
maraca shake
```

This will re-verify all `0` axioms and `0` proof holes across every seed in the workspace.

---

## Benchmarks

Performance comparisons against equivalent Rust crates are tracked at:

<https://github.com/apenugon/rattle-bench>

---

## License

Apache-2.0 — see [LICENSE](./LICENSE) for details.

---

> **Research preview:** Rattle, AnTT, and these seeds are not security audited. Do not use in production.