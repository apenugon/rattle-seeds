# bitfield

Formally verified hardware MMIO register bitfield & bitflags manipulation — zero-overhead, panic-free field extraction, insertion, single-bit test/set/toggle, two's-complement sign extension, and `bitflags`-style flag-set operations.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero panics |

## Install

```sh
maraca add bitfield
```

```toml
[dependencies]
bitfield = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Field validity: `ValidField lsb width` means `1 ≤ width` and `lsb + width ≤ 64`.

| Function | Proven property |
|---|---|
| `mask_bits(width) -> u64` | equals `mask_bits_spec`: `2^width - 1` |
| `field_mask(lsb, width) -> u64` | `mask_bits(width) << lsb`, valid when `ValidField lsb width` |
| `get_bits(reg, lsb, width) -> u64` | equals `get_bits_spec`: `(reg / 2^lsb) % 2^width` — exact field extraction |
| `set_bits(reg, lsb, width, val) -> u64` | equals `set_bits_spec`: clear field mask then OR in `val & mask`, all other bits of `reg` preserved |
| `get_bit(reg, bit) -> bool` | exact test of bit `bit` for `ValidBit bit` (`bit < 64`) |
| `set_bit(reg, bit, on) -> u64` | equals `set_bit_spec`: set or clear via `bit_or`/`bit_and not64` |
| `toggle_bit(reg, bit) -> u64` | exact XOR with `2^bit` |
| `sign_extend(val, bits) -> i64` | equals `sign_extend_spec`: two's-complement interpretation of the low `bits` bits — `low < 2^(bits-1)` stays positive, else wraps to `low - 2^bits` |
| `flags_contains(flags, mask) -> bool` | true iff `(flags & mask) == mask` |
| `flags_intersects(flags, mask) -> bool` | true iff `(flags & mask) != 0` |
| `flags_insert(flags, mask) -> u64` | exact `flags \| mask` |
| `flags_remove(flags, mask) -> u64` | exact `flags & !mask` |
| `flags_count(flags) -> u32` | equals `flags_count_spec`: exact population count over all 64 bits (`count_ones`) |

## Usage

```rust
use bitfield::{field_mask, flags_contains, flags_insert, get_bits, set_bits, sign_extend};

// MMIO register field read/write
let reg: u64 = 0xDEAD_BEEF;
let field = get_bits(reg, 8, 12);
assert_eq!(field, (reg >> 8) & 0xfff);

let updated = set_bits(reg, 8, 12, 0xabc);
assert_eq!(get_bits(updated, 8, 12), 0xabc);
assert_eq!(updated & !field_mask(8, 12), reg & !field_mask(8, 12)); // other bits intact

// Sign extension of a 12-bit hardware field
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