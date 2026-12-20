# utf8

**100% mathematically spec-verified** (`4/4 full_spec`, `0` axioms, `0` holes, `6/6` proof-level mutants killed = `100.0%`) AVX2 `u8x32` SIMD RFC 3629 UTF-8 validator, ASCII detector, valid-prefix locator, and Unicode scalar counter for Rattle.

## Highlights

- **Exact RFC 3629 Compliance:** Every public function (`is_ascii`, `valid_utf8_prefix_len`, `is_valid_utf8`, `count_chars`) is machine-checked in AnTT bit-for-bit against the recursive RFC 3629 specifications (`is_ascii_list`, `valid_utf8_prefix`, `is_valid_utf8_spec`, `count_chars_spec`) — rejecting overlong encodings, UTF-16 surrogates (`U+D800..=U+DFFF`), codepoints `> U+10FFFF`, and truncated sequences.
- **Verified AVX2 `u8x32` Fast-Paths:**
  - `is_ascii`: 256-byte unrolled `u8x32` OR-tree (`simd_ge(0x80).any()`).
  - `valid_utf8_prefix_len`: 128-byte and 32-byte `u8x32` ASCII fast-paths formally proved equivalent to byte-by-byte RFC 3629 validation.
  - `count_chars`: 128-byte unrolled `u8x32` `(v & 0xC0) != 0x80` + `VPMOVMSKB` + `POPCNT`.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
utf8 = "0.2.0"
```

```rust
use utf8::{is_ascii, is_valid_utf8, valid_utf8_prefix_len, count_chars};

assert!(is_ascii(b"hello world"));
assert!(is_valid_utf8("héllo 日本語 🚀".as_bytes()));
assert_eq!(count_chars("héllo 日本語 🚀".as_bytes()), 11);
assert_eq!(valid_utf8_prefix_len(&[b'a', b'b', 0xED, 0xA0, 0x80]), 2);
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`4/4` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `6/6` mutants killed (`100.0%`) via `maraca shake --mutate` |
| Unit Tests | `1/1` passing |

## Benchmarks (`AMD Ryzen Threadripper PRO 9955WX`, x86_64 Linux)

| Benchmark | Time |
|---|---|
| `utf8_count_chars` | `0.22 ns/op` |
| `utf8_is_ascii_nonascii` | `0.77 ns/op` |
| `utf8_is_ascii` | `2.64 ns/op` |
| `utf8_valid_utf8_prefix_len` | `5.92 ns/op` |
| `utf8_count_chars_long` | `9.36 ns/op` |
| `utf8_is_valid_utf8` | `23.95 ns/op` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
