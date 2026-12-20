# base58

Formally verified Bitcoin/Solana Base58 encoder and decoder: exact digit-to-ASCII bijection, arbitrary-length codec preserving leading `0x00` bytes as `'1'`, and strict overflow-free u64 codec. Zero `unsafe`, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **9/9 `full_spec`** — every public function proved equal to the exact spec in `specs/Lib.antt` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Tests | 4/4 passing (`maraca verify`) |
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

Alphabet `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz` — ambiguous `0`, `O`, `I`, `l` rejected.

| Function | Proven property |
|---|---|
| `digit_to_char(d) -> Option<u8>` | equals `b58_digit_char d`: digit `0..=57` → ASCII, `None` for `≥ 58` (exact bijection) |
| `char_to_digit(b) -> Option<u8>` | equals `b58_char_digit b`: inverse map rejecting `0`, `O`, `I`, `l` |
| `is_valid_base58(input) -> bool` | equals `all_valid_b58`: every byte in the Base58 alphabet |
| `count_leading_zeros(input) -> usize` | equals `leading_zeros_spec`: exact count of leading `0x00` bytes |
| `count_leading_ones(input) -> usize` | equals `leading_ones_spec`: exact count of leading `'1'` characters |
| `encode_u64(v) -> Vec<u8>` | equals `encode_u64_spec`: minimal big-endian Base58 ASCII (`0` → `b"1"`) |
| `decode_u64(input) -> Option<u64>` | equals `decode_u64_spec`: strict decode rejecting empty input, invalid characters, and `u64` overflow |
| `encode(input) -> Vec<u8>` | equals `b58_encode_spec`: arbitrary-length encode preserving leading `0x00` bytes as `'1'` |
| `decode(input) -> Option<Vec<u8>>` | equals `b58_decode_spec`: arbitrary-length strict decode, `'1'` prefix → `0x00` bytes |

## Usage

Official Bitcoin vectors (in-crate `#[test]`):

```rust
use base58::{encode, decode, encode_u64, decode_u64};

// Leading zero bytes preserved as '1'
assert_eq!(encode(&[0]).as_slice(), b"1");
assert_eq!(encode(b"Hello World!").as_slice(), b"2NEpo7TZRRrLZSi2U");
assert_eq!(decode(b"2NEpo7TZRRrLZSi2U").unwrap().as_slice(), b"Hello World!");
assert_eq!(decode(b"2NEpo7TZ0RrLZSi2U"), None); // '0' not in alphabet

// Strict u64 codec with overflow rejection
assert_eq!(encode_u64(u64::MAX).as_slice(), b"jpXCZedGfVQ");
assert_eq!(decode_u64(b"jpXCZedGfVQ"), Some(u64::MAX));
assert_eq!(decode_u64(b"jpXCZedGfVR"), None);   // u64::MAX + 1 overflow
assert_eq!(decode_u64(b""), None);              // empty rejected
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (10/10)
maraca audit                        # 9/9 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 4/4 test passing
```