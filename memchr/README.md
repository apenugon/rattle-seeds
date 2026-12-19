# memchr ★ Fully Functionally Verified

Formally verified SIMD byte search (AVX2 `u8x32`), reverse search, multi-byte search, byte counting, and substring search (`memmem`).

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add memchr
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `memchr(needle: u8, haystack: &[u8]) -> Option<usize>` | First index where `haystack[i] == needle`, or `None` if absent. Proof: returned index is valid (if `Some idx`) and `haystack[idx]` is indeed `needle`. |
| `memrchr(needle: u8, haystack: &[u8]) -> Option<usize>` | Last index where `haystack[i] == needle`, or `None`. Reverse search with same validity proof. |
| `memchr2(n1: u8, n2: u8, haystack: &[u8]) -> Option<usize>` | First index where `haystack[i]` is `n1` or `n2`. Proof: returned byte is one of the two targets. |
| `memchr3(n1: u8, n2: u8, n3: u8, haystack: &[u8]) -> Option<usize>` | First index where `haystack[i]` is `n1`, `n2`, or `n3`. Proof: returned byte matches one of three targets. |
| `count_byte(needle: u8, haystack: &[u8]) -> usize` | Count occurrences of `needle`. Proof: count is bounded by haystack length, and zero for empty input. |
| `memmem(haystack: &[u8], needle: &[u8]) -> Option<usize>` | Fast SIMD substring search (Wojciech Muła's first+last byte parallel filter). Proof: returned index fits within bounds, needle non-empty check, and first byte matches. |

## Performance Design

- **AVX2 SIMD (`u8x32`)**: 4×-unrolled 128-byte main loops for `memchr`, `memrchr`, `count_byte`, using `VPCMPEQB` + `VPMOVMSKB` + `TZCNT`/`POPCNT`.
- **32-way parallel filter** for `memmem`: checks first+last byte simultaneously before interior verification.
- **Zero runtime bounds checks**: all slice indexing proven via AnTT.
- **Scalar tail**: efficient handling of remaining bytes < 32.

📖 [Full API reference](https://maraca.dev/seeds/memchr)

## License

Apache-2.0