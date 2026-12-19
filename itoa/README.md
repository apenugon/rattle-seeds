# itoa ★ Fully Functionally Verified

Formally verified high-speed decimal integer formatter using 4-digit/2-digit `DEC_DIGITS_LUT` algorithm, zero allocations, zero bounds checks, inspired by `dtolnay/itoa`.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add itoa
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `format_u64_buf(n: u64, buf: &mut [u8; 20]) -> usize` | Format `u64` into tail of fixed buffer; returns start index. Proof: index < 20, decimal length bounds for u64. |
| `write_u64(n: u64, dst: &mut [u8]) -> Option<usize>` | Format `u64` into slice. Proof: bytes written fit in range `1..=20`, dst length bounds respected. |
| `write_i64(n: i64, dst: &mut [u8]) -> Option<usize>` | Format `i64` with optional leading `-`. Proof: bytes written in `1..=20`, sign handled correctly. |
| `write_u32(n: u32, dst: &mut [u8]) -> Option<usize>` | Format `u32` into slice. Proof: length `1..=10`, buffer bounds. |
| `write_i32(n: i32, dst: &mut [u8]) -> Option<usize>` | Format `i32` with optional `-`. Proof: length `1..=11`. |
| `write_u128(n: u128, dst: &mut [u8]) -> Option<usize>` | Format `u128`. Proof: length `1..=39`, buffer bounds. |
| `write_i128(n: i128, dst: &mut [u8]) -> Option<usize>` | Format `i128` with sign. Proof: length `1..=40`. |
| `format_u64(n: u64) -> Vec<u8>` | Allocate and format `u64`. Proof: vector length in `1..=20`. |
| `format_i64(n: i64) -> Vec<u8>` | Allocate and format `i64`. Proof: length `1..=20`. |

## Performance Design

- **2-digit LUT (`DEC_DIGITS_LUT`)**: 200-byte lookup table for two ASCII decimal digits at once; halves the number of table accesses.
- **8-digit SWAR-like parallelism**: splits by `10^8` to extract 8 digits in parallel 32-bit arithmetic, avoiding serial division.
- **Stack-allocated buffers**: no heap allocations; all formatting writes to fixed arrays.
- **Zero bounds checks**: all indexing proven via AnTT (fixed-size buffers, bounded loops).

📖 [Full API reference](https://maraca.dev/seeds/itoa)

## License

Apache-2.0