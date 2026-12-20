# uuid

Formally verified RFC 9562 UUID: v4/v7 construction, variant/version inspection, and single-instruction SIMD (`u8x16` `VPSHUFB`) hyphenated/simple formatting & parsing.

| | |
|---|---|
| Verification | **100% `full_functional`** — every public function carries machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`); no `full_spec` value-level spec |
| Axioms / proof holes | **0 / 0** |
| Totality | every public function `#[total]` (memory-safe, panic-free) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add uuid
```

```toml
[dependencies]
uuid = "0.1.1"
```

## Proven API

RFC 9562 field layout pinned exactly: `VersionOf b = b / 16` (top nibble of byte 6), `IsRfc9562Variant b8 = b8 / 64 ≡ 2` (top two bits `10`, i.e. `0x80..=0xBF`).

| Function | Proven property |
|---|---|
| `Uuid::from_bytes(bytes)` / `Uuid::as_bytes()` | round-trip exact: `result.bytes ≡ bytes`, borrow returns stored bytes |
| `Uuid::nil()` | 16 bytes, `bytes[0] = 0`, `bytes[15] = 0` |
| `Uuid::max()` | 16 bytes, `bytes[0] = 255`, `bytes[15] = 255` |
| `Uuid::is_nil()` / `Uuid::is_max()` | `true` implies first byte `0` / `255` respectively |
| `Uuid::version()` | `result < 16` and `≡ VersionOf byte 6` (exact top-nibble extraction) |
| `Uuid::is_rfc9562_variant()` | `true` implies `IsRfc9562Variant byte 8` (bits `10`) |
| `Uuid::new_v4_from_random(rand_bytes)` | proven `version ≡ 4` and RFC 9562 variant stamped into the raw bytes |
| `Uuid::new_v7(unix_ms, rand10)` | proven version `7` and RFC 9562 variant; ms timestamp in big-endian bytes 0–5 |
| `Uuid::format_simple()` / `format_hyphenated()` | exact 32-byte / 36-byte lowercase-hex renderings (SIMD `VPSHUFB` swizzle) |
| `Uuid::parse(src)` | exact strict parser: `Ok` iff canonical hyphenated (36B) or simple (32B) form; `Err(InvalidLength)` / `Err(InvalidHyphen)` otherwise |

## Usage

```rust
use uuid::{Error, Uuid};

assert_eq!(Uuid::nil().format_hyphenated().as_slice(), b"00000000-0000-0000-0000-000000000000");
assert_eq!(Uuid::max().format_hyphenated().as_slice(), b"ffffffff-ffff-ffff-ffff-ffffffffffff");

let v4 = Uuid::new_v4_from_random([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]);
assert_eq!(v4.version(), 4);
assert!(v4.is_rfc9562_variant());
assert_eq!(Uuid::parse(v4.format_hyphenated().as_slice()).unwrap(), v4);

// RFC 9562 example v7 (unix ts 0x017F22E279B0)
let v7 = Uuid::new_v7(0x017F_22E2_79B0, [0x7c, 0xc3, 0x98, 0xc4, 0xdc, 0x0c, 0x0c, 0x07, 0x39, 0x8f]);
assert_eq!(v7.version(), 7);
assert_eq!(Uuid::parse(v7.format_simple().as_slice()).unwrap(), v7);

assert_eq!(Uuid::parse(b"too-short"), Err(Error::InvalidLength));
assert_eq!(Uuid::parse(b"00000000x0000-0000-0000-000000000000"), Err(Error::InvalidHyphen));
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```