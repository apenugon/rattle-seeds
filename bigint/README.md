# bigint

Fast, formally verified fixed-width 256-bit unsigned integer (`U256 = [u64; 4]` little-endian limbs) with exact mathematical spec compliance for Ethereum EVM arithmetic, cryptography, and finance. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public method proved equal to the exact mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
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

Mathematical value: `u256_val [l0, l1, l2, l3] = l0 + l1 * 2^64 + l2 * 2^128 + l3 * 2^192`; exact overflow/borrow theorems; widening multiplication with 512-bit split.

| Method | Proven property |
|---|---|
| `U256::zero() -> U256` | exact `u256_val result.limbs ≡ 0` |
| `U256::from_u64(v) -> U256` | exact `u256_val result.limbs ≡ v` |
| `U256::from_u128(v) -> U256` | exact `u256_val result.limbs ≡ v` (128-bit value preserved) |
| `is_zero() -> bool` | biconditional: `true` iff `u256_val self.limbs ≡ 0` |
| `cmp_val(other) -> i8` | equals `cmp256`: exact trichotomy `-1`, `0`, `1` against `u256_val` |
| `overflowing_add(other) -> (U256, bool)` | exact overflow theorem: `u256_val sum + cond carry (2^256) 0 ≡ a + b` |
| `overflowing_sub(other) -> (U256, bool)` | exact borrow theorem: `u256_val diff + u256_val b ≡ u256_val a + cond borrow (2^256) 0` |
| `wrapping_add(other) -> U256` | equals `wrap_add`: exact `(a + b) % 2^256` |
| `wrapping_sub(other) -> U256` | equals `wrap_sub`: exact `(a + 2^256 - b) % 2^256` |
| `saturating_add(other) -> U256` | equals `sat_add`: exact `min(a + b, 2^256 - 1)` |
| `saturating_sub(other) -> U256` | equals `sat_sub`: exact `if a < b then 0 else a - b` |
| `widening_mul_u64(rhs) -> (U256, u64)` | exact 512-bit split: `u256_val lo + hi * 2^256 ≡ u256_val self * rhs` |
| `to_be_bytes() -> [u8; 32]` | equals `u256_be_bytes`: exact big-endian 32-byte serialization |
| `from_be_bytes(bytes) -> U256` | equals `u256_of_be_bytes`: exact Horner accumulation `acc * 256 + byte` |
| `bit_and(other) -> U256` | equals `and256`: exact per-limb bitwise AND |
| `bit_or(other) -> U256` | equals `or256`: exact per-limb bitwise OR |
| `bit_xor(other) -> U256` | equals `xor256`: exact per-limb bitwise XOR |

## Usage

```rust
use bigint::U256;

// Exact constructors
let z = U256::zero();
assert!(z.is_zero());

let a = U256::from_u64(42);
assert_eq!(a.limbs, [42, 0, 0, 0]);

// Overflow detection
let max = U256 { limbs: [u64::MAX, u64::MAX, u64::MAX, u64::MAX] };
let (sum, over) = max.overflowing_add(&U256::from_u64(1));
assert!(over);
assert_eq!(sum.limbs, [0, 0, 0, 0]);

// Exact widening multiply with 512-bit split
let (lo, hi) = max.widening_mul_u64(2);
assert_eq!(hi, 1);
assert_eq!(lo.limbs, [u64::MAX - 1, u64::MAX, u64::MAX, u64::MAX]);

// Big-endian round-trip
let a = U256 { limbs: [1, 2, 3, 4] };
let bytes = a.to_be_bytes();
let back = U256::from_be_bytes(&bytes);
assert_eq!(back.limbs, [1, 2, 3, 4]);

// Trichotomy comparison
let a = U256::from_u64(7);
let b = U256::from_u64(9);
assert_eq!(a.cmp_val(&b), -1);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```