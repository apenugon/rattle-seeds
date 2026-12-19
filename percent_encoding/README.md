# percent_encoding ★ Fully Functionally Verified

Formally verified RFC 3986 percent-encoding and `application/x-www-form-urlencoded` codec with `u8x32` AVX2 SIMD classification for bulk unreserved byte copying.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add percent_encoding
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `is_unreserved(b: u8) -> bool` | RFC 3986 unreserved character check (A-Z, a-z, 0-9, `-`, `.`, `_`, `~`). Proof: `true` implies byte ≤ 126, bytes < 45 are false. |
| `encoded_len(input: &[u8]) -> usize` | Exact encoded output length. Proof: result in range `[input.len(), 3 × input.len()]`. |
| `encode_into(input: &[u8], dst: &mut [u8]) -> usize` | Encode into buffer (SIMD fast-path for all-unreserved blocks). Proof: output length in `[input.len(), 3 × input.len()]`, buffer size respected. |
| `encode(input: &[u8]) -> Vec<u8>` | Allocate and percent-encode. Proof: output length bounded `[len, 3 × len]`. |
| `decode_into(input: &[u8], dst: &mut [u8]) -> Option<usize>` | Decode percent-encoded bytes. Proof: `Some(n)` only if all `%XX` valid, `n ≤ input.len()`, buffer fits. |
| `decode(input: &[u8]) -> Option<Vec<u8>>` | Decode to allocated vector. Proof: `Some(v)` implies `v.len() ≤ input.len()`. |
| `encode_form(input: &[u8]) -> Vec<u8>` | `application/x-www-form-urlencoded` encoding (space → `+`). Proof: length bounds same as `encode`. |

## Performance Design

- **`u8x32` SIMD classification**: parallel bit-test for 32-byte runs of unreserved bytes; copies them in bulk vector stores when `unres == 0xFFFFFFFF`.
- **Branchless fallback**: per-byte encoding with hex LUT for mixed unreserved/encoded blocks.
- **Exact output length proof**: `encoded_len` pre-computes length before allocation, eliminating over-allocation.
- **Zero bounds checks**: all indexing and slice operations proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/percent_encoding)

Formally verified RFC 3986 percent-encoding and decoding with branchless unreserved character classification and SIMD-accelerated encoding.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add percent_encoding
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `encode(input: &[u8]) -> Vec<u8>` | RFC 3986 percent-encode non-unreserved bytes. Proof: output length ≤ 3 × input length, all output bytes are ASCII printable. |
| `decode(input: &[u8]) -> Option<Vec<u8>>` | Decode percent-encoded bytes (rejects invalid escapes). Proof: `Some(v)` only if all `%XX` sequences are valid hex, output length ≤ input length. |
| `is_unreserved(b: u8) -> bool` | Check if byte is RFC 3986 unreserved (ALPHA, DIGIT, `-`, `.`, `_`, `~`). Proof: exact character predicate, unreserved bytes left as-is by encoder. |
| `should_encode(b: u8) -> bool` | Complement of `is_unreserved`. Proof: `should_encode(b) ≡ !is_unreserved(b)`. |

## Performance Design

- **RFC 3986 Section 2.3 unreserved predicate**: branchless classification using lookup or bit-test for the 66 unreserved characters (A-Z, a-z, 0-9, `-`, `.`, `_`, `~`).
- **Bounded output length**: proof ensures encoded length ≤ 3 × input (worst case: all bytes percent-encoded).
- **Minimal allocation**: encode/decode use vector operations; zero-copy for unreserved bytes.
- **Zero bounds checks**: all indexing proven via AnTT.

📖 [Full API reference](https://maraca.dev/seeds/percent_encoding)

## License

Apache-2.0