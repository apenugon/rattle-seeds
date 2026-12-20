# base58

Formally verified Bitcoin/Solana Base58 encoder and decoder: exact digit-to-ASCII bijection, arbitrary-length codec preserving leading `0x00` bytes as `'1'`, and strict overflow-free u64 codec. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add base58
```

```toml
[dependencies]
base58 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Bitcoin/Solana alphabet: `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz` (58 chars, excluding `0`, `O`, `I`, `l`); leading `0x00` ↔ `'1'` bytes preserved; u64 overflow strict.

| Function | Proven property |
|---|---|
| `digit_to_char(d) -> Option<u8>` | equals `b58_digit_char`: exact bijection `0..57` → alphabet, `None` for `≥ 58` |
| `char_to_digit(b) -> Option<u8>` | equals `b58_char_digit`: inverse bijection, rejects `0`, `O`, `I`, `l` |
| `is_valid_base58(input) -> bool` | equals `all_valid_b58`: exact alphabet membership predicate |
| `count_leading_zeros(input) -> usize` | equals `leading_zeros_spec`: exact count of leading `0x00` bytes |
| `count_leading_ones(input) -> usize` | equals `leading_ones_spec`: exact count of leading `'1'` chars |
| `encode_u64(v) -> Vec<u8>` | equals `encode_u64_spec`: minimal big-endian Base58, `0` → `b"1"` |
| `decode_u64(input) -> Option<u64>` | equals `decode_u64_spec`: strict u64 decode, rejects empty, invalid, overflow |
| `encode(input) -> Vec<u8>` | equals `b58_encode_spec`: arbitrary-length codec, leading `0x00` → `'1'` |
| `decode(input) -> Option<Vec<u8>>` | equals `b58_decode_spec`: arbitrary-length decode, leading `'1'` → `0x00` |

## Usage

```rust
use base58::{digit_to_char, char_to_digit, is_valid_base58, encode_u64, decode_u64,
             encode, decode};

// Exact alphabet bijection
assert_eq!(digit_to_char(0), Some(b'1'));
assert_eq!(char_to_digit(b'1'), Some(0));
assert_eq!(char_to_digit(b'0'), None);  // look-alike rejected
assert_eq!(char_to_digit(b'O'), None);
assert_eq!(char_to_digit(b'I'), None);
assert_eq!(char_to_digit(b'l'), None);

// Strict u64 codec
assert_eq!(encode_u64(0).as_slice(), b"1");
assert_eq!(encode_u64(u64::MAX).as_slice(), b"jpXCZedGfVQ");
assert_eq!(decode_u64(b"jpXCZedGfVQ"), Some(u64::MAX));
assert_eq!(decode_u64(b"jpXCZedGfVR"), None);  // overflow

// Official Bitcoin vectors
assert_eq!(encode(&[]).as_slice(), b"");
assert_eq!(encode(&[0]).as_slice(), b"1");
assert_eq!(encode(&[0, 0]).as_slice(), b"11");
assert_eq!(encode(b"Hello World!").as_slice(), b"2NEpo7TZRRrLZSi2U");
assert_eq!(decode(b"2NEpo7TZRRrLZSi2U").unwrap().as_slice(), b"Hello World!");
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```