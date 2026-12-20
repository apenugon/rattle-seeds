# `base58`

Formally verified Bitcoin & Solana Base58 encoder and decoder for Rattle (`123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz`).

## Highlights

- **9/9 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`100.0%` proof-mutation kill rate** via `maraca shake --mutate`).
- **Complete mathematical specs in `specs/Lib.antt`:**
  - `digit_to_char` / `char_to_digit`: exact 58-character Bitcoin/Solana bijection rejecting look-alikes `0`, `O`, `I`, `l`.
  - `is_valid_base58`: exact recursive alphabet membership predicate `all_valid_b58`.
  - `count_leading_zeros` / `count_leading_ones`: exact recursive leading `0x00` and `'1'` counters.
  - `encode_u64` / `decode_u64`: exact base-58 `u64` codec rejecting empty input, invalid chars, and `u64::MAX + 1` overflow.
  - `encode` / `decode`: full arbitrary-length Bitcoin/Solana Base58 codec preserving leading `0x00` ↔ `'1'` bytes, cross-checked against official Bitcoin test vectors.

## Quick Start

```toml
# maraca.toml
[dependencies]
base58 = "0.1.0"
```

```rust
use base58::{decode, encode};

assert_eq!(encode(b"Hello World!").as_slice(), b"2NEpo7TZRRrLZSi2U");
assert_eq!(decode(b"2NEpo7TZRRrLZSi2U").unwrap().as_slice(), b"Hello World!");
```
