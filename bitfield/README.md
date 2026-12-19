# bitfield

Formally verified hardware MMIO register bitfield extraction, insertion, sign-extension, and bitflags.

```
maraca add bitfield
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead, `#[total]` Rattle seeds
for OS kernels, hypervisors, bootloaders, and device drivers, with every public function
machine-checked in AnTT (`0` axioms, `0` proof holes).

## Use cases

- Device drivers: decoding/encoding MMIO control & status registers.
- Kernel interrupt controllers: IRQ/status flag sets and per-bit testing.
- Bootloaders: parsing hardware capability registers before handoff.
- Hypervisors: EPT/VMCS control bits and guest register field manipulation.

## Public API

| Item | Description |
| --- | --- |
| `mask_bits(width) -> u64` | `(1 << width) - 1`, `u64::MAX` for width 64 |
| `field_mask(lsb, width) -> u64` | shifted mask over bits `[lsb, lsb + width)` |
| `get_bits(reg, lsb, width) -> u64` | extract a register field |
| `set_bits(reg, lsb, width, val) -> u64` | insert field, other bits untouched |
| `get_bit(reg, bit) -> bool` | single-bit test |
| `set_bit(reg, bit, on) -> u64` | set or clear one bit |
| `toggle_bit(reg, bit) -> u64` | flip one bit |
| `sign_extend(val, bits) -> i64` | two's-complement sign extension (1..=64 bits) |
| `flags_contains` / `flags_intersects` | `bitflags`-style queries |
| `flags_insert` / `flags_remove` / `flags_count` | flag set mutation and popcount |

## Formal verification guarantees

AnTT specifications live in `specs/Lib.antt` (`ValidBit`, `ValidField`, `get_bits_spec`,
`mask_bits_spec`, `IsSigned64`); every public function carries machine-checked contracts:

- `get_bits` ensures `result ≡ (reg / 2^lsb) % 2^width` and `result < 2^width`.
- `mask_bits` / `field_mask` ensure exact `mask_bits_spec` equivalence.
- `get_bit`, `toggle_bit` ensure exact bit-level semantics (`bit_xor` / shift-parity).
- `set_bit`, `set_bits` ensure the result stays a well-formed `u64` register value.
- `flags_remove` ensures the masked-out bits are provably clear; `flags_count ≤ 64`.

**100% of public functions functionally verified — `0` axioms, `0` proof holes, zero panics.**

## Quick usage

```rust
let reg: u64 = 0xDEAD_BEEF_CAFE_BABE;
let reg = set_bits(reg, 8, 12, 0xABC);
assert_eq!(get_bits(reg, 8, 12), 0xABC);
assert_eq!(sign_extend(0xFF, 8), -1);
assert!(flags_contains(0b1101, 0b1001));
```

## License

Apache-2.0. See [LICENSE](LICENSE).