# crc32c

Formally verified Castagnoli CRC-32C checksum (NVMe, ext4, Btrfs, iSCSI, RocksDB) using zero-axiom Slicing-by-16, including LevelDB/gRPC mask & unmask. The fast 16-table implementation is proved *exactly equivalent* to the bit-by-bit reference for arbitrary-length inputs.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the bit-by-bit Castagnoli spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero panics |

## Install

```sh
maraca add crc32c
```

```toml
[dependencies]
crc32c = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Reversed polynomial pinned exactly: `poly_castagnoli = 0x82F63B78`; `init = xorout = 0xFFFFFFFF`. `ValidCrc32c c` means `c < 2^32`.

| Function | Proven property |
|---|---|
| `crc_bit_step(c) -> u32` | equals `crc_bit_step`: LSB-first step `c & 1 ? (c >> 1) ^ poly : c >> 1` |
| `crc_byte_bits(c) -> u32` | equals `crc_byte_bits`: 8 composed bit steps |
| `crc_step_byte(crc, byte) -> u32` | equals `crc_step_byte`: byte-level CRC step `crc_byte_bits(crc ^ byte)` |
| `crc_init() -> u32` | equals `crc_init`: `0xFFFFFFFF` |
| `crc_finalize(crc) -> u32` | equals `crc_finalize`: `crc ^ 0xFFFFFFFF` |
| `crc32c_fold(state, data) -> u32` | verified Slicing-by-16 fold, equal to spec `crc32c_fold` |
| `Crc32c::new()` | initial state `crc_init()` |
| `Crc32c::update(&data)` | stepwise `crc32c_fold` compositionality |
| `Crc32c::finalize()` | equals `crc_finalize state` |
| `crc32c_update(running, data) -> u32` | equals `crc32c_update_spec`: extend a finalized checksum |
| `crc32c(data) -> u32` | equals `crc32c_spec`: full one-shot CRC-32C |
| `crc32c_bytes_le(data) -> [u8; 4]` | equals `crc32c_bytes_le_spec`: little-endian on-disk encoding |
| `mask(crc) -> u32` | equals `crc32c_mask_spec`: `(rotate_right 15 + 0xA282EAD8) % 2^32` (LevelDB / RocksDB / gRPC) |
| `unmask(masked) -> u32` | equals `crc32c_unmask_spec`: inverse of `mask` |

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

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```