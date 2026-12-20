# bigint

Fast, formally verified fixed-width 256-bit unsigned integer (`U256 = [u64; 4]` little-endian limbs) with exact mathematical spec compliance for Ethereum EVM arithmetic, cryptography, and finance. Zero `unsafe`, zero axioms, zero proof holes.

| | |
|---|---|
| Version | `0.1.0` |
| Verification | **17/17 `full_spec`** — every public method proved equal to the exact mathematical spec in `specs/Lib.antt` centered on `u256_val limbs = l0 + l1·2^64 + l2·2^128 + l3·2^192` (`maraca audit`, PASSED ✓) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (4/4, `maraca audit --mutate`) |
| Tests | 9/9 passing (`maraca verify`) |
| Runtime | zero `unsafe`; every method `#[total]` |

## Install

```sh
maraca add bigint
```

```toml
[dependencies]
bigint = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `zero() -> U256` | proved `u256_val = 0` |
| `from_u64(v)` / `from_u128(v)` | exact value preservation into low limb(s) |
| `is_zero() -> bool` | exact biconditional `u256_val self = 0` |
| `cmp_val(other) -> i8` | equals `cmp256`: exact trichotomy on the mathematical value |
| `overflowing_add(other) -> (U256, bool)` | exact overflow flag + `sum + flag·2^256 = a + b` theorem |
| `overflowing_sub(other) -> (U256, bool)` | exact borrow flag + `result + b = a + flag·2^256` theorem |
| `wrapping_add(other) -> U256` | exact `(a + b) mod 2^256` |
| `wrapping_sub(other) -> U256` | exact `(a + 2^256 − b) mod 2^256` |
| `saturating_add(other) -> U256` | exact `min(a + b, 2^256 − 1)` |
| `saturating_sub(other) -> U256` | exact `if a < b then 0 else a − b` |
| `widening_mul_u64(rhs) -> (U256, u64)` | exact 320-bit product split `lo + hi·2^256 = a·b` (`wide_mul_lo`/`wide_mul_hi`) |
| `to_be_bytes() -> [u8; 32]` / `from_be_bytes(&[u8; 32])` | exact big-endian roundtrip (`u256_be_bytes`/`u256_of_be_bytes`) |
| `bit_and` / `bit_or` / `bit_xor` | limb-wise exact bitwise equality with `and256`/`or256`/`xor256` |

## Usage

In-crate `#[test]` vectors:

```rust
use bigint::U256;

let max = U256 { limbs: [u64::MAX; 4] };
let one = U256::from_u64(1);

// Exact overflow theorem
assert_eq!(max.wrapping_add(&one).limbs, [0, 0, 0, 0]);   // mod 2^256
assert_eq!(max.saturating_add(&one).limbs, max.limbs);    // saturates

// Exact borrow theorem: 5 - 9 wraps
assert!(U256::from_u64(5).overflowing_sub(&U256::from_u64(9)).1);

// Big-endian roundtrip (EVM word format)
let a = U256 { limbs: [1, 2, 3, 4] };
assert_eq!(U256::from_be_bytes(&a.to_be_bytes()), a);

// Exact comparison on the mathematical value
assert_eq!(U256::from_u64(42).cmp_val(&U256::from_u128(1u128 << 64)), -1);
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (4/4)
maraca audit                        # 17/17 full_spec, 0 axioms, 0 proof holes, PASSED ✓
maraca verify                       # VERIFIED ✔, 9/9 test passing
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
