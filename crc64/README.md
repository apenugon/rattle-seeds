# crc64

**100% mathematically spec-verified** (`12/12 full_spec`, `0` axioms, `0` holes, `11/11` proof-level mutants killed = `100.0%`) CRC-64/NVME (NVMe 2.0 / AWS S3 / Linux kernel Rocksoft) and CRC-64/XZ (ECMA-182) checksums, incremental hashers, and big-endian wire encoding for Rattle. Zero heap allocations, zero `unsafe`.

## Highlights

- **Two proven polynomials:** `POLY_NVME = 0x9a6c_9329_ac4b_c9b5` and `POLY_XZ = 0xc96c_5795_d787_0f42`, both with `init = xorout = 0xffff_ffff_ffff_ffff`, each machine-checked to its AnTT spec.
- **Generic poly-parameterized fold:** `crc64_with_poly` / `crc64_update_with_poly` fold from arbitrary state with the exact `crc64_fold_spec`; NVME / XZ one-shots are pinned specializations.
- **AWS S3 wire encoding:** `crc64_nvme_bytes_be` proved equal to `crc64_nvme_bytes_be_spec` — the exact big-endian form used by `x-amz-checksum-crc64nvme`.

## Quick Start

```sh
maraca add crc64
```

```toml
[dependencies]
crc64 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `bit_step(poly: u64, c: u64) -> u64` | equals `crc64_bit_step`: reflected single-bit step `(c & 1) ? (c >> 1) ^ poly : c >> 1` |
| `step_byte(poly: u64, crc: u64, b: u8) -> u64` | equals `crc64_step_byte`: 8 composed bit steps on `crc ^ b` |
| `crc64_fold(poly: u64, state: u64, data: &[u8]) -> u64` | equals `crc64_fold_spec`: byte-by-byte fold from arbitrary state |
| `Crc64Nvme::new() -> Crc64Nvme` | initial state ≡ `CRC64_INIT = 0xffff_ffff_ffff_ffff` |
| `Crc64Nvme::update(&mut self, data: &[u8])` | equals `crc64_fold_spec POLY_NVME` composition |
| `Crc64Nvme::finalize() -> u64` | equals `crc64_finalize_spec`: xorout applied |
| `crc64_with_poly(poly: u64, data: &[u8]) -> u64` | equals `crc64_with_poly_spec`: fold from `init` then finalize — generic full CRC |
| `crc64_update_with_poly(poly: u64, running: u64, data: &[u8]) -> u64` | equals `crc64_update_with_poly_spec`: incremental continuation of a finalized checksum |
| `crc64_nvme(data: &[u8]) -> u64` | special case of `crc64_with_poly_spec` at `POLY_NVME` |
| `crc64_nvme_update(running: u64, data: &[u8]) -> u64` | incremental NVME continuation at `POLY_NVME` |
| `crc64_xz(data: &[u8]) -> u64` | full CRC at `POLY_XZ` (ECMA-182 / `.xz`) |
| `crc64_nvme_bytes_be(data: &[u8]) -> [u8; 8]` | equals `crc64_nvme_bytes_be_spec`: big-endian wire encoding (AWS S3 `x-amz-checksum-crc64nvme`) |

## Usage

```rust
use crc64::{Crc64Nvme, crc64_nvme, crc64_nvme_bytes_be, crc64_xz};

// Official check vector
assert_eq!(crc64_nvme(b"123456789"), 0xae8b_1486_0a79_9888);

// Incremental hashing matches one-shot
let mut h = Crc64Nvme::new();
h.update(b"1234");
h.update(b"56789");
assert_eq!(h.finalize(), crc64_nvme(b"123456789"));

// AWS S3 big-endian wire encoding
let _ = crc64_nvme_bytes_be(b"payload");

// CRC-64/XZ (ECMA-182)
assert_eq!(crc64_xz(b"123456789"), 0x995dc9bb6a8310c7);
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`12/12` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `11/11` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `2/2` passing |

## Verify

```sh
maraca audit                # 100% full_spec (12/12), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 2/2 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (11/11)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
## License

Apache-2.0 (declared in [`maraca.toml`](maraca.toml)).