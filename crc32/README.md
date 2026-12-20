# crc32

**100% mathematically spec-verified** (`12/12 full_spec`, `0` axioms, `0` holes, `11/11` proof-level mutants killed = `100.0%`) IEEE 802.3 CRC-32 (RFC 1952, reflected polynomial `0xEDB88320`) using Slicing-by-16 lookup tables **proved equal** to the bit-serial spec, plus a streaming API. Zero `unsafe`, zero heap allocations.

## Highlights

- **Formally Verified Slicing-by-16:** `step16` processes 16 bytes per iteration via `T0..T15` with a balanced XOR tree, machine-checked equal to 16 iterations of the RFC 1952 bit-by-bit `crc_step_byte` recurrence.
- **Exact polynomial constants:** reflected `POLY = 0xEDB8_8320`, `init = xorout = 0xFFFFFFFF`, output range `ValidCrc32` (all 32 bits).
- **Streaming compositionality:** `Crc32::update` proved equal to `crc32_fold(state, data)`; `crc32_update` extends a finalized checksum with an exact `crc32_update_spec`.

## Quick Start

```sh
maraca add crc32
```

```toml
[dependencies]
crc32 = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `crc_bit_step(c: u32) -> u32` | equals `crc_bit_step`: LSB-first step `if c & 1 { (c >> 1) ^ POLY } else { c >> 1 }` |
| `crc_byte_bits(c: u32) -> u32` | equals `crc_byte_bits`: 8 composed bit steps |
| `crc_step_byte(crc: u32, byte: u8) -> u32` | equals `crc_step_byte`: byte-level CRC step |
| `crc_init() -> u32` | equals `crc_init`: `0xFFFFFFFF` |
| `crc_finalize(crc: u32) -> u32` | equals `crc_finalize`: `crc ^ 0xFFFFFFFF` |
| `crc32_fold(state: u32, rest: &[u8]) -> u32` | equals `crc32_fold_spec`: Slicing-by-16 fold of the running state |
| `Crc32::new() -> Crc32` | initial state ≡ `crc_init` |
| `Crc32::update(&mut self, data: &[u8])` | state ≡ `crc32_fold(state, data)` — incremental chunks equal one pass |
| `Crc32::finalize() -> u32` | equals `crc_finalize(state) ∧ ValidCrc32` |
| `crc32_update(running: u32, data: &[u8]) -> u32` | equals `crc32_update_spec`: `finalize(fold(finalize(running), data))` |
| `crc32(data: &[u8]) -> u32` | equals `crc32_spec ∧ ValidCrc32`: complete one-shot CRC-32 |
| `crc32_bytes_le(data: &[u8]) -> [u8; 4]` | equals `crc32_bytes_le_spec`: `crc32(data)` serialized little-endian |

## Usage

```rust
use crc32::{crc32, crc32_bytes_le, Crc32};

// RFC 1952 official check value
assert_eq!(crc32(b""), 0x0000_0000);
assert_eq!(crc32(b"123456789"), 0xCBF4_3926);
assert_eq!(crc32(b"hello world"), 0x0D4A_1185);
assert_eq!(crc32(b"The quick brown fox jumps over the lazy dog"), 0x414F_A339);

// Little-endian byte form (as stored by zlib/PNG-style headers)
assert_eq!(crc32_bytes_le(b"123456789"), [0x26, 0x39, 0xF4, 0xCB]);

// Streaming: chunked updates proved equal to the one-shot digest
let mut h = Crc32::new();
h.update(b"1234");
h.update(b"56789");
assert_eq!(h.finalize(), 0xCBF4_3926);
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