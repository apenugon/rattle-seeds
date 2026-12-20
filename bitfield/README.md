# bitfield

Formally verified hardware MMIO register bitfield extraction, insertion, two's-complement sign-extension, and `bitflags`-style flag-set operations. Zero-overhead, panic-free — every operation is in-bounds by construction.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe`, zero panics |

## Install

```sh
maraca add bitfield
```

```toml
[dependencies]
bitfield = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

Field validity: `ValidField lsb width` means `1 ≤ width` and `lsb + width ≤ 64`. Single-bit: `ValidBit bit` means `bit < 64`.

| Function | Proven property |
|---|---|
| `mask_bits(width) -> u64` | equals `mask_bits_spec`: `2^width - 1` (full `u64::MAX` for `width = 64`) |
| `field_mask(lsb, width) -> u64` | `mask_bits(width) << lsb`, valid when `ValidField lsb width` |
| `get_bits(reg, lsb, width) -> u64` | equals `get_bits_spec`: `(reg / 2^lsb) % 2^width`; `result < 2^width` |
| `set_bits(reg, lsb, width, val) -> u64` | equals `set_bits_spec`: clear field mask, OR in `val & mask`; other bits preserved |
| `get_bit(reg, bit) -> bool` | exact test of bit `bit` for `ValidBit bit` |
| `set_bit(reg, bit, on) -> u64` | equals `set_bit_spec`: set or clear via `bit_or`/`bit_and` with `not64` |
| `toggle_bit(reg, bit) -> u64` | exact XOR with `2^bit` |
| `sign_extend(val, bits) -> i64` | equals `sign_extend_spec`: two's-complement interp of low `bits` bits; wraps to `low - 2^bits` when `low ≥ 2^(bits-1)` |
| `flags_contains(flags, mask) -> bool` | iff `(flags & mask) == mask` |
| `flags_intersects(flags, mask) -> bool` | iff `(flags & mask) != 0` |
| `flags_insert(flags, mask) -> u64` | exact `flags \| mask` |
| `flags_remove(flags, mask) -> u64` | exact `flags & !mask`; `result & mask ≡ 0` |
| `flags_count(flags) -> u32` | equals `flags_count_spec`: population count over all 64 bits; `≤ 64` |

## Usage

```rust
use bitfield::{field_mask, flags_contains, flags_insert, get_bits, set_bits, sign_extend};

// MMIO register field read/write
let reg: u64 = 0xDEAD_BEEF_CAFE_BABE;
let updated = set_bits(reg, 8, 12, 0xABC);
assert_eq!(get_bits(updated, 8, 12), 0xABC);
assert_eq!(updated & !field_mask(8, 12), reg & !field_mask(8, 12)); // other bits intact

// Two's-complement sign extension of a 12-bit field
assert_eq!(sign_extend(0x800, 12), -2048i64);

// Bitflags
let flags: u64 = 0b1010;
assert!(flags_contains(flags_insert(flags, 0b0101), 0b1111));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```