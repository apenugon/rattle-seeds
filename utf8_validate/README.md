# utf8_validate

**100% mathematically spec-verified** strict RFC 3629 / Unicode Table 3-7 UTF-8 validator, Unicode scalar value codec, and codepoint counter for Rattle — zero `unsafe`, zero axioms, zero proof holes, and **100.0%** AnTT proof-level mutants killed.

## Verification Certificate

- **Version:** `0.1.0` (zero dependencies)
- **Spec compliance:** `7/7 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Strictness:** Rejects overlong sequences (`C0 80`, `E0 80 80`, `F0 80 80 80`), UTF-16 surrogates (`ED A0 80`..`ED BF BF`), codepoints `> U+10FFFF` (`F4 90 80 80`, `F5..`), truncated sequences, and bare continuation bytes (`80..BF`).

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked Spec |
|---|---|
| `is_ascii(bs) -> bool` | `result ≡ all_ascii_spec bs.now` (exact recursive `< 0x80` predicate) |
| `is_valid_scalar(cp) -> bool` | `result ≡ is_scalar_spec cp` (`cp <= 0x10FFFF && !(0xD800..=0xDFFF)`) |
| `utf8_len(cp) -> Option<usize>` | `result ≡ utf8_len_spec cp` (exact `1..=4` byte width or `None`) |
| `encode_codepoint(cp) -> Option<Vec<u8>>` | `result ≡ encode_codepoint_spec cp` (exact minimal RFC 3629 UTF-8 encoding) |
| `decode_first(bs) -> Option<(u32, usize)>` | `result ≡ decode_first_spec bs.now` (exact strict RFC 3629 single-scalar decoder) |
| `count_codepoints(bs) -> Option<usize>` | `result ≡ count_codepoints_spec bs.now` (exact Unicode scalar count or `None`) |
| `is_valid_utf8(bs) -> bool` | `result ≡ valid_utf8_spec bs.now` (exact whole-buffer RFC 3629 validity) |

## Usage

Current version `0.1.0`. Exact `maraca.toml` dependency snippet (`[dependencies]` is empty — zero deps):

```toml
[dependencies]
utf8_validate = "^0.1.0"
```

```rust
use utf8_validate::{is_valid_utf8, count_codepoints, encode_codepoint, decode_first};

assert!(is_valid_utf8("Hello é € 🦀".as_bytes()));
assert_eq!(count_codepoints("Hello é € 🦀".as_bytes()), Some(11));
assert!(!is_valid_utf8(&[0xED, 0xA0, 0x80])); // UTF-16 surrogate rejected
```
