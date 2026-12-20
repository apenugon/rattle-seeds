# uuid_v7

Formally verified RFC 9562 UUIDv7, UUIDv4, Nil, and Max builder, parser, formatter, and inspector. The v7 bit layout (48-bit BE `unix_ts_ms` | version 7 | `rand_a` | variant | `rand_b`) is proved byte-for-byte. Zero allocation, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (14/14, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]`; 3/3 unit tests passing |

## Install

```sh
maraca add uuid_v7
```

```toml
[dependencies]
uuid_v7 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The v7 and v4 layouts, canonical lowercase `8-4-4-4-12` formatter, and strict 36-byte case-insensitive parser are each defined exactly (`build_v7_spec`, `build_v4_spec`, `format_uuid_spec`, `parse_uuid_spec`) with the version nibble, variant bits, and hyphen positions pinned.

| Function | Proven property |
|---|---|
| `nil_uuid() -> [u8; 16]` | equals `nil_uuid_spec`: 16 zero bytes |
| `max_uuid() -> [u8; 16]` | equals `max_uuid_spec`: 16 `0xff` bytes |
| `is_nil(u) -> bool` | equals `is_nil_spec`: all 16 bytes zero |
| `is_max(u) -> bool` | equals `is_max_spec`: all 16 bytes `0xff` |
| `build_v7(unix_ts_ms, rand_a, rand_b) -> [u8; 16]` | equals `build_v7_spec`: RFC 9562 §5.7 exact bit layout |
| `build_v4(rand_hi, rand_lo) -> [u8; 16]` | equals `build_v4_spec`: RFC 9562 §5.4 exact bit layout |
| `get_version(u) -> u8` | equals `get_version_spec`: `u[6] >> 4` |
| `is_rfc_variant(u) -> bool` | equals `is_rfc_variant_spec`: `(u[8] >> 6) == 2` |
| `v7_timestamp_ms(u) -> u64` | equals `v7_timestamp_ms_spec`: 48-bit big-endian ms extraction |
| `format_uuid(u) -> [u8; 36]` | equals `format_uuid_spec`: canonical lowercase `8-4-4-4-12` |
| `parse_uuid(s) -> Option<[u8; 16]>` | equals `parse_uuid_spec`: strict 36-byte case-insensitive hex parser |

## Usage

```rust
use uuid_v7::{build_v7, format_uuid, get_version, parse_uuid, v7_timestamp_ms};

// RFC 9562 Appendix A.6 official UUIDv7 vector
let u = build_v7(0x017F_22E2_79B0, 0x0CC3, 0x18C4_DC0C_0C07_398F);
assert_eq!(&format_uuid(&u), b"017f22e2-79b0-7cc3-98c4-dc0c0c07398f");
assert_eq!(v7_timestamp_ms(&u), 0x017F_22E2_79B0);
assert_eq!(get_version(&u), 7);

// Strict parse round-trips
assert_eq!(parse_uuid(&format_uuid(&u)), Some(u));
assert_eq!(parse_uuid(b"not-a-uuid"), None);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (14/14)
maraca audit                       # 100% full_spec (11/11), 0 axioms, 0 proof holes
```