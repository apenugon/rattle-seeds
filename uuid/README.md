# uuid ★ Fully Functionally Verified

Formally verified RFC 9562 UUID with SIMD `u8x16` `swizzle_dyn` (`VPSHUFB`) + `interleave` vector formatting (32 hex bytes in ~6 instructions), plus verified v4/v7 constructors and strict hyphenated/simple parsing.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add uuid
```

## Exported Public Functions

| Function | Contract |
|----------|----------|| `Uuid::from_bytes(bytes: [u8; 16]) -> Uuid` | Construct UUID from 16 raw bytes. Proof: bytes preserved exactly. |
| `Uuid::as_bytes(&self) -> &[u8; 16]` | Borrow underlying bytes. Proof: returned bytes ≡ stored bytes. |
| `Uuid::nil() -> Uuid` | Nil UUID (all zeros). Proof: bytes[0] = 0, bytes[15] = 0. |
| `Uuid::max() -> Uuid` | Max UUID (all 0xff). Proof: bytes[0] = 255, bytes[15] = 255. |
| `Uuid::is_nil(&self) -> bool` | Check if all-zero. Proof: `true` implies bytes[0] = 0. |
| `Uuid::is_max(&self) -> bool` | Check if all-0xff. Proof: `true` implies bytes[0] = 255. |
| `Uuid::version(&self) -> u8` | Extract RFC 9562 version (top nibble of byte 6). Proof: result < 16, equals `VersionOf` of byte 6. |
| `Uuid::is_rfc9562_variant(&self) -> bool` | Check standard variant (top 2 bits of byte 8 = `10`). Proof: `true` implies `IsRfc9562Variant` of byte 8. |
| `Uuid::new_v4_from_random(rand_bytes: [u8; 16]) -> Uuid` | Construct v4 (random) UUID. Proof: version ≡ 4, RFC 9562 variant. |
| `Uuid::new_v7(unix_ms: u64, rand10: [u8; 10]) -> Uuid` | Construct v7 (time-ordered) UUID. Proof: version ≡ 7, RFC 9562 variant. |

Plus SIMD formatting/parsing functions for hyphenated and simple UUID formats.

## Performance Design

- **`u8x16` SIMD `swizzle_dyn` (`VPSHUFB`)**: formats all 16 UUID bytes into 32 hex chars in ~6 instructions using parallel nibble-to-ASCII encoding.
- **`interleave` vector operation**: merges high/low nibbles into correct order.
- **Branchless v4/v7 constructors**: modulo + bit-clearing for version and variant fields.
- **Zero bounds checks**: all indexing into fixed-size `[u8; 16]` proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/uuid)

## License

Apache-2.0