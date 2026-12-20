# x25519

Formally verified RFC 7748 X25519 elliptic-curve Diffie-Hellman key exchange over Curve25519 (`GF(2^255 - 19)`), using constant-time 5×51-bit radix-`2^51` field arithmetic and Bernstein's optimal 11-mul + 250-sq addition chain — proved bit-for-bit equivalent to the algebraic RFC 7748 specification in AnTT (`7/7 full_spec`).

| | |
|---|---|
| Policy | `full_spec` |
| Verification | **7/7 `full_spec` — Fully Spec-Verified** |
| Proof mutation | **8/8 mutants killed (100.0%) ✔** (`maraca shake --mutate`) |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; constant-time 5×51-bit `u64`/`u128` field arithmetic & branchless `cswap` |

## Install

```sh
maraca add x25519
```

```toml
[dependencies]
x25519 = "0.3.0"
```

## Proven API (`specs/Lib.antt`)

Every public function carries a machine-checked AnTT `ensures` contract proving exact equivalence to RFC 7748 over `GF(2^255 - 19)`:

- **5×51-bit field arithmetic (`fe_reduce`, `fe_add`, `fe_sub`, `fe_mul`, `fe_sq`, `fe_mul_121665`):** proved exact modulo `p = 2^255 - 19` with tight limb-bound invariants (`< 2^51 + 2^20`) ruling out `u64`/`u128` overflow and underflow.
- **Branchless `cswap` & canonical `pack25519`:** proved exact conditional swap and canonical constant-time reduction modulo `p` to 32 little-endian bytes (`little_endian 32 (fe_val n % P25519)`).
- **Fermat inversion (`inv25519`):** Bernstein's 11-mul + 250-sq addition chain is proved algebraically equal to `gf_pow_bin 255 z (P25519 - 2)` (`z^(2^255 - 21) mod p`).
- **255-round Montgomery ladder:** differential-`cswap` loop invariant proves exact equivalence to `montgomery_ladder_prefix u z 255`.

| Function | Proven property |
|---|---|
| `clamp_byte0(b: u8) -> u8` | `result ≡ bit_and b 248` (RFC 7748 §5) |
| `clamp_byte31(b: u8) -> u8` | `result ≡ bit_or (bit_and b 127) 64` (RFC 7748 §5) |
| `clamp_scalar(scalar: &[u8; 32]) -> [u8; 32]` | `result ≡ clamp_scalar_spec scalar.now` |
| `x25519(scalar: &[u8; 32], u_coord: &[u8; 32]) -> [u8; 32]` | `result ≡ x25519_spec scalar.now u_coord.now` (full RFC 7748 §5 Montgomery ladder) |
| `public_key(scalar: &[u8; 32]) -> [u8; 32]` | `result ≡ public_key_spec scalar.now` (`x25519_spec scalar BASEPOINT`) |
| `bytes_or_fold(acc: u8, rest: &[u8]) -> u8` | `result ≡ or_fold acc rest.now` |
| `is_all_zero(key: &[u8; 32]) -> bool` | `result ≡ is_all_zero_spec key.now` |

## Usage

```rust
use x25519::{public_key, x25519, is_all_zero};

let alice_priv: [u8; 32] = [7u8; 32];
let bob_priv: [u8; 32] = [9u8; 32];
let alice_pub = public_key(&alice_priv);
let bob_pub = public_key(&bob_priv);
let shared_a = x25519(&alice_priv, &bob_pub);
let shared_b = x25519(&bob_priv, &alice_pub);
assert_eq!(shared_a, shared_b);
assert!(!is_all_zero(&shared_a));
```

## Verify

```sh
maraca audit --level full_spec     # 7/7 full_spec, 0 axioms, 0 proof holes
maraca shake --mutate              # 8/8 mutants killed (100.0%)
```

## License

Apache-2.0
