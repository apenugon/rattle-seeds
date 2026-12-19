# rattle-crc32

IEEE 802.3 CRC-32 (polynomial `0xEDB88320`) with a slicing-by-16 tables implementation, proven equivalence to the bit-by-bit RFC 1952 spec with zero axioms.

## Install

```sh
maraca add crc32
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `crc_bit_step` / `crc_byte_bits` / `crc_step_byte` | bit-level steps | `≡` matching spec fns |
| `crc_init` / `crc_finalize` | `() -> 0xFFFFFFFF` / `(u32) -> u32` | `≡` matching specs |
| `crc32_fold` | `(u32, &mut [u8])` | unfoldable folding spec |
| `Crc32` | `new(); update(&mut, &[u8]); finalize() -> u32` | `update ≡ crc32_fold`; `finalize ≡ crc_finalize ∧ ValidCrc32` |
| `crc32_update` | `(running: u32, data: &[u8]) -> u32` | `crc32_update_spec ∧ ValidCrc32` |
| `crc32` | `(&[u8]) -> u32` | `crc32_spec ∧ ValidCrc32` |
| `crc32_bytes_le` | `(&[u8]) -> [u8;4]` | `crc32_bytes_le_spec` (little-endian bytes) |

## Formal Verification Guarantees

- `specs/Lib.antt` gives the ground-truth chain: `poly_ieee`, `crc_bit_step`, `crc_byte_bits`, `crc_step_byte`, `crc_init`, `crc_finalize`, plus `ValidCrc32` (`c < 2^32`).
- `proofs/Lib.antt` proves the **slicing-by-16 tables** (`T0..T15`, balanced XOR tree) are equivalent to the bit-by-bit spec — every one of the 16×256 = 4096 table entries discharged by `refl` (`t0_ok..t15_ok`).
- Key lemmas: `crc_bit_step_linear`, `crc_fold16_tree`, `split_state16`, `step1-returns`, `step16-returns`, `crc32_fold-returns`.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**
- Test vector: `crc32(b"123456789") == 0xCBF43926`.

## Performance & Implementation Highlights

- Slicing-by-16 processes 16 bytes per iteration through a balanced XOR tree of table lookups.
- The fast path is a *proved* refinement of the reference bit-serial algorithm — speed with zero trust.
- Streaming API (`Crc32`, `crc32_update`) for incremental hashing with resumption across buffers.

## Quick Usage

```rattle
let mut c = crc32::Crc32::new();
c.update(&data[0..1024]);
let sum = c.finalize();          // ≡ verified crc32(&data)
```

## License

Apache-2.0