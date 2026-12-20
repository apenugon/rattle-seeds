# net_headers

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `6/6` proof-level mutants killed = `100.0%`) zero-copy Ethernet II, IPv4, UDP, and TCP packet parser with **AVX2 `u32x8` SIMD RFC 1071 Internet checksum** for Rattle.

## Highlights

- **Formally Proved AVX2 SIMD RFC 1071 Checksum:** `internet_checksum` accumulates 32 bytes per iteration into 8 parallel little-endian `u32` lanes (`u32x8`), carry-folds every 512 KiB to eliminate `u64` overflow for arbitrary slice lengths, and byte-swaps once at the end — proved bit-for-bit identical to the canonical big-endian `rfc1071_checksum` spec.
- **Real Bug Caught by Formal Verification:** `fold_ones_complement` uses 1×32-bit + 3×16-bit carry folds so every `u64` in `0..=u64::MAX` (including `0x0001_0000_FFFF_FFFF`, which overflows after only 2×16-bit folds) folds to the exact mathematical `rfc1071_fold sum`.
- **Exact Zero-Copy L2/L3/L4 Wire Parsers:** `parse_eth`, `parse_ipv4`, `parse_udp`, `parse_tcp`, and `parse_packet` are proved field-for-field against IEEE 802.3 / RFC 791 / RFC 768 / RFC 793, including exact error variants on malformed/truncated packets and exact payload slice bounds.

## Quick Start

```toml
[dependencies]
net_headers = "0.2.0"
```

```rust
use net_headers::{internet_checksum, verify_ipv4_checksum};

let rfc_vec = [0x00u8, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7];
assert_eq!(internet_checksum(&rfc_vec), 0x220D);
assert!(verify_ipv4_checksum(&hdr));
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**, `maraca audit` PASSED ✓) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules (`maraca verify`) |
| Proof Mutation Testing | `6/6` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `1/1` passing (RFC 1071 carry-fold + SIMD vectors + full packet parse) |

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `fold_ones_complement(sum: u64) -> u16` | exact `rfc1071_fold` for all `2^64` inputs |
| `internet_checksum(data) -> u16` | AVX2 8-lane SIMD ≡ big-endian `rfc1071_checksum` |
| `verify_ipv4_checksum(hdr) -> bool` | exact `rfc1071_checksum hdr == 0` |
| `parse_eth(pkt)` | `TooShort` iff `< 14` bytes; exact dst/src MAC + ethertype slices |
| `parse_ipv4(buf)` | exact IHL bounds, version/length/checksum validation |
| `parse_udp` / `parse_tcp` | exact 8-byte / `20..=60`-byte headers, data-offset math |
| `parse_packet(pkt)` | complete Eth + IPv4 + L4 summary with exact payload bounds |

Error taxonomy: `TooShort`, `InvalidVersion`, `InvalidHeaderLength`, `InvalidChecksum`, `UnsupportedEtherType`.

## Verify

```sh
maraca audit --mutate   # 6/6 mutants killed (100%), 8/8 full_spec, PASSED ✓
maraca verify           # 1/1 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](LICENSE).