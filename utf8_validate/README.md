# utf8_validate

Formally verified strict RFC 3629 / Unicode Table 3-7 UTF-8 validator, scalar-value codec, and codepoint counter. Surrogate range, over-long encodings, and out-of-range lead bytes are all rejected exactly. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]`; 3/3 unit tests passing |

## Install

```sh
maraca add utf8_validate
```

```toml
[dependencies]
utf8_validate = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The scalar predicate (`cp ≤ 0x10FFFF` and not in `D800..DFFF`) and the strict second-byte rules for 3-/4-byte leads (`lead2_ok`) are defined exactly, then composed into a fuel-bounded whole-buffer validator and counter that reject over-longs, surrogates, and truncated tails.

| Function | Proven property |
|---|---|
| `is_ascii(bs) -> bool` | equals `all_ascii_spec`: every byte `< 128` |
| `is_valid_scalar(cp) -> bool` | equals `is_scalar_spec`: `cp ≤ 0x10FFFF`, not a surrogate |
| `utf8_len(cp) -> Option<usize>` | equals `utf8_len_spec`: exact 1..=4 encoded length, `None` for non-scalar |
| `encode_codepoint(cp) -> Option<Vec<u8>>` | equals `encode_codepoint_spec`: exact RFC 3629 1..=4 byte encoding |
| `decode_first(bs) -> Option<(u32, usize)>` | equals `decode_first_spec`: single codepoint + byte length, strict continuation checks |
| `count_codepoints(bs) -> Option<usize>` | equals `count_codepoints_spec`: whole-buffer codepoint count, `None` if invalid |
| `is_valid_utf8(bs) -> bool` | equals `valid_utf8_spec`: whole-buffer RFC 3629 validity |

## Usage

```rust
use utf8_validate::{count_codepoints, decode_first, is_valid_utf8, utf8_len};

// Surrogates and out-of-range scalars rejected
assert_eq!(utf8_len(0x7F), Some(1));
assert_eq!(utf8_len(0x800), Some(3));
assert_eq!(utf8_len(0xD800), None); // surrogate

// Strict whole-buffer validation
assert!(is_valid_utf8(b"héllo ✓"));
assert!(!is_valid_utf8(&[0xC0, 0x80]));       // over-long encoding
assert!(!is_valid_utf8(&[0xE0, 0x41, 0x80])); // bad second byte

// Single-codepoint decode + count
assert_eq!(decode_first("✓".as_bytes()), Some((0x2713, 3)));
assert_eq!(count_codepoints("héllo".as_bytes()), Some(5));
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (10/10)
maraca audit                       # 100% full_spec (7/7), 0 axioms, 0 proof holes
```