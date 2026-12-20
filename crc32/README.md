# crc32

Formally verified IEEE 802.3 CRC-32 (RFC 1952, reflected polynomial `0xEDB88320`) with a slicing-by-16 table **proved equal** to the bit-serial spec, plus a streaming API.

| | |
|---|---|
| Verification | **100% functional proof** — every public function carries an AnTT `ensures` contract in `specs/Lib.antt`; the slicing-by-16 table is proved equal to `crc_byte_bits` / `crc_bit_step`, but no value-level `*_spec` postconditions, so no `full_spec` claim |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add crc32
```

```toml
[dependencies]
crc32 = "0.3.1"
```

## Proven API (`specs/Lib.antt`)

Constants pinned exactly: reflected polynomial `0xEDB88320`, init `0xFFFFFFFF`, final XOR `0xFFFFFFFF`, output range `ValidCrc32` (all 32 bits). The 16×256 slicing-by-16 tables are proved byte-for-byte equivalent to 16 iterations of the RFC 1952 bit-by-bit recurrence.

| Function | Proven property |
|---|---|
| `crc_bit_step(c) -> u32` | equals `if c & 1 { (c >> 1) ^ POLY } else { c >> 1 }` (spec recurrence) |
| `crc_byte_bits(c) -> u32` | equals 8 iterated `crc_bit_step` calls (unrolled loop proved equal to the fold) |
| `crc_step_byte(crc, byte) -> u32` | equals the table step, **proved equal** to `crc_byte_bits` |
| `crc_init() -> u32` | equals `0xFFFFFFFF` |
| `crc_finalize(crc) -> u32` | equals `crc ^ 0xFFFFFFFF` |
| `crc32_fold(state, rest) -> u32` | equals `crc32_fold_spec`: byte-exact slice-table fold of the running state |
| `Crc32::new() -> Crc32` | internal state ≡ `crc_init` |
| `Crc32::update(&mut self, data)` | state ≡ `crc32_fold(state, data)` — incremental chunks equal one pass |
| `Crc32::finalize(self) -> u32` | equals `crc_finalize(state) ∧ ValidCrc32` |
| `crc32_update(running, data) -> u32` | equals `crc32_update_spec`: `finalize(fold(finalize(running), data))` |
| `crc32(data) -> u32` | equals `crc32_spec ∧ ValidCrc32`: complete one-shot CRC-32 |
| `crc32_bytes_le(data) -> [u8; 4]` | equals `crc32_bytes_le_spec`: `crc32(data)` serialized little-endian |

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

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes
```