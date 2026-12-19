# atoi ★ Fully Functionally Verified

Formally verified SWAR 8-digit-at-a-time decimal and hexadecimal integer parser with parallel validation and folding using 64-bit bit-parallel arithmetic.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add atoi
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `parse_8_digits_swar(chunk: &[u8]) -> Option<u64>` | Validate and parse exactly 8 ASCII decimal digits. Proof: `Some(v)` only if all 8 bytes are digits `0..9`, result `< 100_000_000`. |
| `parse_u64(src: &[u8]) -> Option<u64>` | Parse unsigned 64-bit decimal. Proof: rejects empty/non-digit/overflow, SWAR acceleration for first 8 digits. |
| `parse_i64(src: &[u8]) -> Option<i64>` | Parse signed 64-bit decimal. Proof: correct sign handling, `i64::MIN` edge case. |
| `parse_u32(src: &[u8]) -> Option<u32>` | Parse unsigned 32-bit decimal. Proof: in-range `0..=4294967295`. |
| `parse_i32(src: &[u8]) -> Option<i32>` | Parse signed 32-bit decimal. Proof: in-range `-2147483648..=2147483647`. |
| `parse_hex_u64(src: &[u8]) -> Option<u64>` | Parse unsigned hex (no `0x` prefix). Proof: valid hex digits, no overflow, length bounded. |

## Performance Design

- **SWAR 8-digit parallelism**: validates 8 ASCII digits and folds them using 3 multiplications instead of 8 serial `mul 10` iterations.
- **Bit-parallel ASCII check**: `(b & 0xF0) == 0x30 && ((b + 6) & 0xF0) == 0x30` verifies all bytes are decimal digits simultaneously.
- **Early overflow detection**: `checked_mul` / `checked_add` reject values > `u64::MAX` immediately.
- **Zero bounds checks**: all indexing proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/atoi)

## License

Apache-2.0