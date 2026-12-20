# crc32c

**100% mathematically spec-verified** (`14/14 full_spec`, `0` axioms, `0` holes, `13/13` proof-level mutants killed = `100.0%`) Castagnoli CRC-32C checksum (NVMe, ext4, Btrfs, iSCSI, RocksDB) using zero-axiom Slicing-by-16, including LevelDB/gRPC mask & unmask for Rattle.

## Highlights

- **Formally Verified Slicing-by-16:** `step16` processes 16 bytes per iteration via `T0..T15` with a balanced XOR tree, machine-checked equal to 16 iterations of the RFC 3720 bit-by-bit Castagnoli recurrence.
- **Exact polynomial constants:** reversed `POLY = 0x82F6_3B78`, `init = xorout = 0xFFFFFFFF`, output range `ValidCrc32c` (`< 2^32`).
- **LevelDB / RocksDB / gRPC mask convention:** `mask(crc) = rotate_right 15 (crc) + 0xA282EAD8 mod 2^32`, `unmask` proved its exact inverse.

## Quick Start

```sh
maraca add crc32c
```

```toml
[dependencies]
crc32c = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `crc_bit_step(c: u32) -> u32` | equals `crc_bit_step`: LSB-first step `c & 1 ? (c >> 1) ^ poly : c >> 1` |
| `crc_byte_bits(c: u32) -> u32` | equals `crc_byte_bits`: 8 composed bit steps |
| `crc_step_byte(crc: u32, byte: u8) -> u32` | equals `crc_step_byte`: byte-level CRC step `crc_byte_bits(crc ^ byte)` |
| `crc_init() -> u32` | equals `crc_init`: `0xFFFFFFFF` |
| `crc_finalize(crc: u32) -> u32` | equals `crc_finalize`: `crc ^ 0xFFFFFFFF` |
| `crc32c_fold(state: u32, data: &[u8]) -> u32` | verified Slicing-by-16 fold, equal to spec `crc32c_fold` |
| `Crc32c::new() -> Crc32c` | initial state ≡ `crc_init` |
| `Crc32c::update(&mut self, data: &[u8])` | stepwise `crc32c_fold` compositionality |
| `Crc32c::finalize() -> u32` | equals `crc_finalize(state)` |
| `crc32c_update(running: u32, data: &[u8]) -> u32` | equals `crc32c_update_spec`: extend a finalized checksum |
| `crc32c(data: &[u8]) -> u32` | equals `crc32c_spec`: full one-shot CRC-32C |
| `crc32c_bytes_le(data: &[u8]) -> [u8; 4]` | equals `crc32c_bytes_le_spec`: little-endian on-disk encoding |
| `mask(crc: u32) -> u32` | equals `crc32c_mask_spec`: `(rotate_right 15 + 0xA282EAD8) mod 2^32` (LevelDB / RocksDB / gRPC) |
| `unmask(masked: u32) -> u32` | equals `crc32c_unmask_spec`: exact inverse of `mask` |

## Usage

```rust
use crc32c::{Crc32c, crc32c, mask, unmask};

// RFC 3720 check vector
assert_eq!(crc32c(b"123456789"), 0xE306_9283);

// Incremental hasher matches one-shot
let mut h = Crc32c::new();
h.update(b"1234");
h.update(b"56789");
assert_eq!(h.finalize(), crc32c(b"123456789"));

// LevelDB / RocksDB / gRPC mask convention
let raw = crc32c(b"hello");
let m = mask(raw);
assert_eq!(unmask(m), raw);
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`14/14` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `13/13` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `2/2` passing |

## Verify

```sh
maraca audit                # 100% full_spec (14/14), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 2/2 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (13/13)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).