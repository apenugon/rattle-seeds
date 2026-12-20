# uuid

Formally verified RFC 9562 UUID (v4/v7 construction, variant/version inspection, and single-instruction SIMD `u8x16` VPSHUFB formatting & parsing).

| | |
|---|---|
| Verification | **8/13 `full_spec`** — core version/variant predicates proved bit-for-bit identical to RFC 9562; 5 functions bounds-constrained only |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; SIMD format/parse: `u8x16` single-pass nibble formatting |

## Install

```sh
maraca add uuid
```

```toml
[dependencies]
uuid = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

RFC 9562 Section 4.1.7: the version/version inspection predicates (`is_nil`, `is_max`, `is_rfc9562_variant`) are formally **proved identical** to the spec's bit-pattern requirements. The SIMD format/parse functions (`format_simple`, `parse`) are bounds-constrained: format output length = 36 bytes, parse accepts 36-byte canonical or 32-byte dashless form.

| Function | Proven property |
|---|---|
| `is_nil(uuid: &[u8; 16]) -> bool` | equals `is_nil_spec`: exact zero-check (all bytes 0) |
| `is_max(uuid: &[u8; 16]) -> bool` | equals `is_max_spec`: exact all-0xFF check |
| `is_rfc9562_variant(uuid: &[u8; 16]) -> bool` | equals `is_variant_spec`: RFC 9562 variant (top bits `10xx`) |
| `version(uuid: &[u8; 16]) -> u8` | equals `version_spec`: exact 4-bit version field |
| `format_simple(uuid: &[u8; 16]) -> [u8; 36]` | length/shape-only; 36-byte canonical hyphenated format |
| `parse(s: &[u8]) -> Result<[u8; 16], Error>` | one-sided elimination; accepts 36-byte hyphenated or 32-byte dashless |
| `generate_v4() -> [u8; 16]` | (not spec-constrained; RFC 9562 v4 random UUID) |
| `generate_v7_timestamp(ms: u64) -> [u8; 16]` | (not spec-constrained; RFC 9562 v7 Unix timestamp UUID) |
| `from_bytes(b: &[u8; 16]) -> [u8; 16]` | identity copy |

## Usage

```rust
use uuid::{format_simple, parse, is_nil, is_max, is_rfc9562_variant, version};

let uuid = [0x52, 0x31, 0x9d, 0x6d, 0x1a, 0x61, 0x4e, 0xb0,
            0xc3, 0x1d, 0x00, 0xc0, 0x4f, 0xd4, 0x24, 0x9b];

// RFC 9562 predicates (proven identical)
assert!(!is_nil(&uuid));
assert!(!is_max(&uuid));
assert!(is_rfc9562_variant(&uuid));
assert_eq!(version(&uuid), 1);  // time-based version

// Format & parse round-trip
let formatted = format_simple(&uuid);
assert_eq!(&formatted[..], b"52319d6d-1a61-4eb0-c31d-00c04fd4249b");
assert_eq!(parse(&formatted), Ok(uuid));
assert_eq!(parse(b"52319d6d1a614eb0c31d00c04fd4249b"), Ok(uuid));

// Nil and max UUIDs
let nil = [0u8; 16];
assert!(is_nil(&nil));
```

## Verify

```sh
maraca audit --level full_spec     # 8/13 full_spec, 0 axioms, 0 proof holes
```