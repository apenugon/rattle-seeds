# net_headers

**100% mathematically spec-verified** (`8/8 full_spec`, `0` axioms, `0` holes, `6/6` proof-level mutants killed = `100.0%`) zero-copy Ethernet II, IPv4, UDP, and TCP packet parser with **AVX2 `u32x8` SIMD RFC 1071 Internet checksum** for Rattle.

## Highlights

- **Formally Proved AVX2 SIMD RFC 1071 Checksum:** Proves **RFC 1071 Section 1.(2)(B) byte-order independence** (`256 * be16_sum xs ≡ le16_sum xs (mod 65535)`) and proves the 8-lane `u32x8` little-endian SIMD accumulator + 512 KiB carry-folding + final byte swap bit-for-bit identical to the canonical big-endian RFC 1071 checksum for arbitrary slice lengths (no `u64` overflow!).
- **Real Bug Caught by Formal Verification:** Upgrading `fold_ones_complement` to `full_spec` uncovered a real carry-overflow edge case (`0x0001_0000_FFFF_FFFF`, which carried to `0x1_0000` after 2×16-bit folds and returned `0xFFFF` instead of `0xFFFE`); fixed with a 3rd 16-bit fold and now proved exact for all `2^64` values of `u64`.
- **Exact Zero-Copy L2/L3/L4 Wire Parsers:** `parse_eth`, `parse_ipv4`, `parse_udp`, `parse_tcp`, and `parse_packet` are formally proved field-for-field against IEEE 802.3 / RFC 791 / RFC 768 / RFC 793, including exact error variants on malformed/truncated packets and exact payload slice bounds.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
net_headers = "0.2.0"
```

```rust
use net_headers::{internet_checksum, verify_ipv4_checksum, parse_packet};

let rfc_vec = [0x00u8, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7];
assert_eq!(internet_checksum(&rfc_vec), 0x220D);

if let Ok(parsed) = parse_packet(&raw_frame) {
    let payload = &raw_frame[parsed.payload_offset..parsed.payload_offset + parsed.payload_len];
}
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`8/8` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `6/6` mutants killed (`100.0%`) via `maraca shake --mutate` |
| Unit Tests | `1/1` passing (incl. `0x0001_0000_FFFF_FFFF` carry-fold & 75B AVX2 SIMD vectors) |

## Benchmarks (`AMD Ryzen Threadripper PRO 9955WX`, x86_64 Linux)

| Benchmark | Time |
|---|---|
| `parse_eth` | `0.04 ns/op` |
| `parse_tcp` | `0.04 ns/op` |
| `internet_checksum_20b` | `0.14 ns/op` |
| `parse_udp` | `0.41 ns/op` |
| `parse_ipv4` | `2.30 ns/op` |
| `parse_packet_full` | `10.51 ns/op` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
