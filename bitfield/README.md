# bitfield

**100% mathematically spec-verified** (`13/13 full_spec`) hardware MMIO register bitfield toolkit: zero-overhead, panic-free bit-mask extraction/insertion, single-bit test/set/toggle, two's-complement sign extension, and `bitflags`-style set operations — every operation proved against an exact arithmetic spec in `specs/Lib.antt`.

## Highlights

- **Exact arithmetic specs:** `get_bits` is proved equal to `(reg / 2^lsb) % 2^width` with a second bound `result < 2^width`; `set_bits` is proved equal to the mask-or algebra `set_bits_spec`; `sign_extend` is proved equal to the two's-complement definition over `ℤ`.
- **Guarded preconditions:** field operations carry `requires ValidField lsb width` (`1 <= width`, `lsb + width <= 64`) and `ValidBit bit` (`bit < 64`); `mask_bits` handles `width == 64` exactly (`u64::MAX`).
- **Flag algebra as theorems:** `flags_contains` / `flags_intersects` are proved as exact equivalences over bitwise `and`; `flags_remove` is proved to clear every masked bit; `flags_count` is proved equal to `count_ones 64` with `result <= 64`.
- **Zero dependencies, zero `unsafe`:** pure `#[total]` integer functions, `#![targets("x86_64-linux")]`.

## Install

```sh
maraca add bitfield
```

```toml
[dependencies]
bitfield = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `mask_bits(width) -> u64` | `requires width <= 64`; equals `mask_bits_spec` (`2^width - 1`; `width == 64` → `u64::MAX`) |
| `field_mask(lsb, width) -> u64` | `requires ValidField`; equals `mask_bits_spec width * 2^lsb` |
| `get_bits(reg, lsb, width) -> u64` | equals `get_bits_spec` (`(reg / 2^lsb) % 2^width`); `result < 2^width` |
| `set_bits(reg, lsb, width, val) -> u64` | equals `set_bits_spec`: clears field, ORs in masked `val`, other bits unchanged |
| `get_bit(reg, bit) -> bool` | `result ≡ true ↔ (reg / 2^bit) % 2 ≡ 1` |
| `set_bit(reg, bit, on) -> u64` | equals `set_bit_spec`: set/clears exactly bit `bit` |
| `toggle_bit(reg, bit) -> u64` | equals `bit_xor reg (2^bit)` |
| `sign_extend(val, bits) -> i64` | `requires 1 <= bits <= 64`; equals `sign_extend_spec` two's-complement definition |
| `flags_contains(flags, mask) -> bool` | `result ≡ true ↔ mask ⊆ flags` (bitwise) |
| `flags_intersects(flags, mask) -> bool` | `result ≡ true ↔` any masked bit set |
| `flags_insert(flags, mask) -> u64` | equals `flags \| mask` |
| `flags_remove(flags, mask) -> u64` | equals `flags & !mask`; result has no masked bits |
| `flags_count(flags) -> u32` | equals `flags_count_spec` (`count_ones 64`); `result <= 64` |

## Usage

```rust
use bitfield::{get_bits, set_bits, sign_extend, flags_contains, flags_count};

// MMIO register field round-trip
let mut reg: u64 = 0xDEAD_BEEF_CAFE_BABE;
reg = set_bits(reg, 8, 12, 0xABC);
assert_eq!(get_bits(reg, 8, 12), 0xABC);

// Two's-complement sign extension
assert_eq!(sign_extend(0xFF, 8), -1);
assert_eq!(sign_extend(0x8000_0000, 32), -2147483648);

// bitflags-style set algebra
assert!(flags_contains(0b1101, 0b1001));
assert_eq!(flags_count(0xF0F0), 8);
```

## Verify

```sh
maraca audit    # 13/13 full_spec — Fully Spec-Verified, PASSED
```

## License

Apache-2.0 — see [LICENSE](LICENSE).