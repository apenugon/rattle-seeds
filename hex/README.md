# hex ★ Fully Functionally Verified

Formally verified SIMD hexadecimal encoder and decoder using AVX2 `u8x32` with `swizzle_dyn`/`VPSHUFB` and `interleave`/`deinterleave`, processing 16 raw bytes (32 hex chars) per iteration.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add hex
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `encode_nibble_lower(n: u8) -> u8` | Encode 4-bit nibble as lowercase hex (`'0'..'9'`, `'a'..'f'`). Proof: exact ASCII codepoint for each nibble value. |
| `encode_nibble_upper(n: u8) -> u8` | Encode 4-bit nibble as uppercase hex. Proof: exact uppercase ASCII encoding. |
| `decode_nibble(b: u8) -> Option<u8>` | Decode single ASCII hex byte to nibble. Proof: `Some(v)` only for valid hex chars, `None` otherwise; decoded value in range `0..16`. |
| `encode_to_slice(src: &[u8], dst: &mut [u8]) -> Result<usize, Error>` | Encode to buffer as lowercase hex. Proof: output length is exactly `2 * input.len()`, fits within buffer. |
| `encode_upper_to_slice(src: &[u8], dst: &mut [u8]) -> Result<usize, Error>` | Encode to buffer as uppercase hex. Proof: exact output length, bounds-safe. |
| `encode(src: &[u8]) -> Result<Vec<u8>, Error>` | Allocate and encode to lowercase hex. Proof: vector length is exactly `2 * input.len()`. |
| `encode_upper(src: &[u8]) -> Result<Vec<u8>, Error>` | Allocate and encode to uppercase hex. Proof: length bound same. |
| `decode_to_slice(src: &[u8], dst: &mut [u8]) -> Result<usize, Error>` | Decode hex from ASCII buffer. Proof: output is `len(src)/2`, all input chars valid, buffer fits. |
| `decode(src: &[u8]) -> Result<Vec<u8>, Error>` | Decode to allocated vector. Proof: `2 * output.len() == input.len()`. |
| `is_valid_hex(src: &[u8]) -> bool` | Fast SIMD validation. Proof: `true` implies even-length ASCII hex. |

## Performance Design

- **AVX2 `u8x32` SIMD**: 32 raw bytes (64 hex chars) per iteration with `VPSHUFB` nibble swizzle and `interleave`/`deinterleave` instructions.
- **Branchless encoding**: arithmetic-based hex encoding using `select` for alpha/digit branching.
- **Efficient validation**: vectorized validity check with early rejection.
- **Zero bounds checks**: all indexing proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/hex)

## License

Apache-2.0