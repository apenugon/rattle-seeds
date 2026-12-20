# uuid_v7

**100% mathematically spec-verified** RFC 9562 UUIDv7, UUIDv4, Nil, and Max builder, parser, formatter, and inspector for Rattle — zero allocation, zero `unsafe`, zero axioms, zero proof holes, and **100.0%** AnTT proof-level mutants killed.

## Verification Certificate

- **Version:** `0.1.0` (zero dependencies)
- **Spec compliance:** `11/11 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Tests:** RFC 9562 Appendix A.6 official UUIDv7 vector (`017f22e2-79b0-7cc3-98c4-dc0c0c07398f`), Nil/Max/v4 round-trips, and strict malformed-input rejection.

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked Spec |
|---|---|
| `nil_uuid() -> [u8; 16]` | `result ≡ nil_uuid_spec` (16 zero bytes) |
| `max_uuid() -> [u8; 16]` | `result ≡ max_uuid_spec` (16 `0xff` bytes) |
| `is_nil(u) -> bool` | `result ≡ is_nil_spec u.now` |
| `is_max(u) -> bool` | `result ≡ is_max_spec u.now` |
| `build_v7(unix_ts_ms, rand_a, rand_b) -> [u8; 16]` | `result ≡ build_v7_spec unix_ts_ms rand_a rand_b` (RFC 9562 §5.7 exact bit layout) |
| `build_v4(rand_hi, rand_lo) -> [u8; 16]` | `result ≡ build_v4_spec rand_hi rand_lo` (RFC 9562 §5.4 exact bit layout) |
| `get_version(u) -> u8` | `result ≡ get_version_spec u.now` (`u[6] >> 4`) |
| `is_rfc_variant(u) -> bool` | `result ≡ is_rfc_variant_spec u.now` (`(u[8] >> 6) == 2`) |
| `v7_timestamp_ms(u) -> u64` | `result ≡ v7_timestamp_ms_spec u.now` (48-bit big-endian ms extraction) |
| `format_uuid(u) -> [u8; 36]` | `result ≡ format_uuid_spec u.now` (canonical lowercase `8-4-4-4-12`) |
| `parse_uuid(s) -> Option<[u8; 16]>` | `result ≡ parse_uuid_spec s.now` (strict 36-byte case-insensitive hex parser) |

## Usage

Current version `0.1.0`. Exact `maraca.toml` dependency snippet (`[dependencies]` is empty — zero deps):

```toml
[dependencies]
uuid_v7 = "^0.1.0"
```

```rust
use uuid_v7::{build_v7, format_uuid, parse_uuid, v7_timestamp_ms};

let u = build_v7(0x017F_22E2_79B0, 0x0CC3, 0x18C4_DC0C_0C07_398F);
assert_eq!(&format_uuid(&u), b"017f22e2-79b0-7cc3-98c4-dc0c0c07398f");
assert_eq!(v7_timestamp_ms(&u), 0x017F_22E2_79B0);
assert_eq!(parse_uuid(&format_uuid(&u)), Some(u));
```
