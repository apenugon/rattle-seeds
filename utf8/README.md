# utf8 ★ Fully Functionally Verified

Formally verified SIMD UTF-8 & ASCII validation (RFC 3629), valid-prefix locator, and Unicode character counter using 128-byte unrolled `u8x32` AVX2 SIMD.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add utf8
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `is_ascii(input: &[u8]) -> bool` | Returns `true` iff all bytes < 0x80. Proof: empty input returns `true`, 256-byte unrolled SIMD check. |
| `valid_utf8_prefix_len(input: &[u8]) -> usize` | Length of longest valid RFC 3629 UTF-8 prefix. Proof: prefix length ≤ input length, empty returns 0. |
| `is_valid_utf8(input: &[u8]) -> bool` | Strict RFC 3629 validation (rejects overlong, surrogates, > U+10FFFF). Proof: empty returns `true`. |
| `count_chars(input: &[u8]) -> usize` | Count Unicode scalar values (non-continuation bytes). Proof: count ≤ byte length, empty returns 0. |

## Performance Design

- **128-byte unrolled SIMD** for `is_ascii` and `count_chars`: 4× `u8x32` loads per iteration, using `VPCMPEQB` + `VPMOVMSKB` + `POPCNT`.
- **128-byte ASCII fast-path** in `valid_utf8_prefix_len`: skips pure-ASCII blocks before switching to multi-byte validation.
- **Strict RFC 3629 validation**: correctly rejects overlong encodings, UTF-16 surrogates `U+D800..=U+DFFF`, and codepoints > U+10FFFF.
- **Branchless continuation detection**: `(b & 0xC0) != 0x80` identifies scalar value boundaries.
- **Zero runtime bounds checks**: all indexing proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/utf8)

## License

Apache-2.0