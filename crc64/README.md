# crc64

Formally verified CRC-64/NVME (NVMe 2.0 / AWS S3 / Linux kernel Rocksoft) and CRC-64/XZ (ECMA-182) checksums, incremental hashers, and big-endian wire encoding. Zero heap allocations, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact reflected bit-step / byte-fold / finalize spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero heap allocations |

## Install

```sh
maraca add crc64
```

```toml
[dependencies]
crc64 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Polynomials pinned exactly: `POLY_NVME = 0x9a6c_9329_ac4b_c9b5`, `POLY_XZ = 0xc96c_5795_d787_0f42`, with `init = xorout = 0xffff_ffff_ffff_ffff`.

| Function | Proven property |
|---|---|
| `bit_step(poly, c) -> u64` | equals `crc64_bit_step`: reflected single-bit step `(c & 1) ? (c >> 1) ^ poly : c >> 1` |
| `step_byte(poly, crc, b) -> u64` | equals `crc64_step_byte`: 8 composed bit steps on `crc ^ b` |
| `crc64_fold(poly, state, data) -> u64` | equals `crc64_fold_spec`: byte-by-byte fold from arbitrary state |
| `Crc64Nvme::new()` | initial state `CRC64_INIT = 0xffff_ffff_ffff_ffff` |
| `Crc64Nvme::update(&data)` | equals `crc64_fold_spec POLY_NVME` composition |
| `Crc64Nvme::finalize()` | equals `crc64_finalize_spec`: xorout applied |
| `crc64_with_poly(poly, data) -> u64` | equals `crc64_with_poly_spec`: fold from `init` then finalize — generic full CRC |
| `crc64_update_with_poly(poly, running, data) -> u64` | equals `crc64_update_with_poly_spec`: incremental continuation of a finalized checksum |
| `crc64_nvme(data) -> u64` | special case of `crc64_with_poly_spec` at `POLY_NVME` |
| `crc64_nvme_update(running, data) -> u64` | incremental NVME continuation at `POLY_NVME` |
| `crc64_xz(data) -> u64` | full CRC at `POLY_XZ` (ECMA-182 / `.xz`) |
| `crc64_nvme_bytes_be(data) -> [u8; 8]` | equals `crc64_nvme_bytes_be_spec`: big-endian wire encoding (AWS S3 `x-amz-checksum-crc64nvme`) |

## Usage

```rust
use crc64::{Crc64Nvme, crc64_nvme, crc64_xz};

// Official check vector
assert_eq!(crc64_nvme(b"123456789"), 0xae8b_1486_0a79_9888);

// Incremental hashing matches one-shot
let mut h = Crc64Nvme::new();
h.update(b"1234");
h.update(b"56789");
assert_eq!(h.finalize(), crc64_nvme(b"123456789"));

// CRC-64/XZ (ECMA-182)
assert_eq!(crc64_xz(b"123456789"), 0x995dc9bb6a8310c7);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```