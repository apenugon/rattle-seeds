# utf8

Formally verified SIMD (128-byte unrolled `u8x32` AVX2) ASCII fast-path, RFC 3629 UTF-8 validator, valid-prefix locator, and Unicode character counter.

| | |
|---|---|
| Verification | **100% `full_functional`** — every public function carries machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`); no `full_spec` value-level spec |
| Axioms / proof holes | **0 / 0** |
| Totality | every public function `#[total]` (memory-safe, panic-free) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add utf8
```

```toml
[dependencies]
utf8 = "0.1.1"
```

## Proven API

Byte predicates are proven exact; bulk functions are proven bounded and empty-input exact, with RFC 3629 strictness covered by the tested vector suite.

| Function | Proven property |
|---|---|
| `is_ascii(input) -> bool` | empty input → `true`; 128-byte unrolled SIMD check that every byte `< 0x80` |
| `valid_utf8_prefix_len(input) -> usize` | equals `ValidPrefixBound`: `0 ≤ result ≤ input.len()`; empty → `0`; 128-byte ASCII fast-path then RFC 3629 walk |
| `is_valid_utf8(input) -> bool` | empty → `true`; strict RFC 3629: rejects overlong (`C0 80`), surrogates (`ED A0 80`), `> U+10FFFF` (`F4 90 80 80`), truncation |
| `count_chars(input) -> usize` | equals `CharCountBound`: `0 ≤ result ≤ input.len()`; empty → `0`; SIMD `POPCNT` over non-continuation bytes |

## Usage

```rust
use utf8::{count_chars, is_ascii, is_valid_utf8, valid_utf8_prefix_len};

assert!(is_ascii(b""));
assert!(is_valid_utf8(b""));
assert_eq!(count_chars(b""), 0);

// Valid 2-, 3-, 4-byte sequences
let utf8_ok = "héllo 日本語 🚀".as_bytes();
assert!(is_valid_utf8(utf8_ok));
assert_eq!(count_chars(utf8_ok), 11);

// Strict RFC 3629 rejections
assert!(!is_valid_utf8(&[0xC0, 0x80]));            // overlong NUL
assert!(!is_valid_utf8(&[0xED, 0xA0, 0x80]));      // surrogate U+D800
assert!(!is_valid_utf8(&[0xF4, 0x90, 0x80, 0x80])); // > U+10FFFF

// Longest valid prefix locator
assert_eq!(valid_utf8_prefix_len(&[b'a', b'b', 0xED, 0xA0, 0x80]), 2);
```

## Performance Design

- **128-byte unrolled SIMD** for `is_ascii` and `count_chars`: 4× `u8x32` loads per iteration, `VPCMPEQB` + `VPMOVMSKB` + `POPCNT`.
- **128-byte ASCII fast-path** in `valid_utf8_prefix_len` skips pure-ASCII blocks before switching to scalar multi-byte validation.

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```