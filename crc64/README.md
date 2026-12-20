# crc64

**100% mathematically spec-verified** **CRC-64/NVME** (NVMe 2.0 / AWS S3 `x-amz-checksum-crc64nvme` / Linux kernel Rocksoft) and **CRC-64/XZ** (ECMA-182) checksums and incremental hashers for Rattle.

- **11/11 public functions `full_spec ★`** — every output is proved bit-for-bit equal to the reflected bit-by-bit CRC-64 specification in `specs/Lib.antt`
- **100% AnTT proof-level mutation kill rate** (`maraca shake --mutate`), 0 axioms, 0 proof holes, zero `unsafe`, zero heap allocations
- Verified against official RevEng / NVMe 2.0 / XZ check values (`"123456789"` → `0xae8b14860a799888` for NVMe, `0x995dc9bbdf1939fa` for XZ)

## Usage

```toml
[dependencies]
crc64 = "0.1.0"
```

```rust
use crc64::{crc64_nvme, crc64_xz, crc64_nvme_bytes_be, Crc64Nvme};

assert_eq!(crc64_nvme(b"123456789"), 0xae8b_1486_0a79_9888);
assert_eq!(crc64_xz(b"123456789"), 0x995d_c9bb_df19_39fa);
let s3_bytes = crc64_nvme_bytes_be(b"123456789");
```
