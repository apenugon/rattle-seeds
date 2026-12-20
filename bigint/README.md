# `bigint`

Fast, zero-dependency, **100% mathematically spec-verified (`17/17 full_spec`)** fixed-width 256-bit unsigned integer (`U256 = [u64; 4]` little-endian limbs) for Rattle — built for Ethereum EVM arithmetic, cryptography, and fixed-point finance.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public method on `U256` is `#[total]` and proved **exact** against the mathematical ring value `u256_val [l0, l1, l2, l3] = l0 + l1 * 2^64 + l2 * 2^128 + l3 * 2^192` in `specs/Lib.antt`:

| Method | Machine-Checked Theorem |
|---|---|
| `zero`, `from_u64`, `from_u128` | `u256_val result.limbs ≡ 0 / v` |
| `is_zero` | `result ≡ eqb (u256_val self.limbs) 0` |
| `cmp_val` | Exact trichotomy (`-1`, `0`, `1`) against `u256_val` (`cmp256`) |
| `overflowing_add` | `u256_val sum + cond carry (2^256) 0 ≡ u256_val a + u256_val b` |
| `overflowing_sub` | `u256_val diff + u256_val b ≡ u256_val a + cond borrow (2^256) 0` |
| `wrapping_add`, `wrapping_sub` | Exact `(a + b) % 2^256` and `(a + 2^256 - b) % 2^256` |
| `saturating_add`, `saturating_sub` | Exact `min(a + b, 2^256 - 1)` and `if a < b then 0 else a - b` |
| `widening_mul_u64` | Exact 512-bit split: `u256_val lo + hi * 2^256 ≡ u256_val a * rhs` |
| `to_be_bytes`, `from_be_bytes` | Exact equivalence to Rattle core's canonical `big_endian 32` & `of_big_endian` |
| `bit_and`, `bit_or`, `bit_xor` | Exact per-limb bitwise specifications (`and256`, `or256`, `xor256`) |

## Usage

```toml
[dependencies]
bigint = "0.1.0"
```

```rust
use bigint::U256;

let a = U256::from_u64(u64::MAX);
let (sum, carry) = a.overflowing_add(&U256::from_u64(1));
assert!(!carry && sum.limbs == [0, 1, 0, 0]);
```

## License

Apache-2.0
