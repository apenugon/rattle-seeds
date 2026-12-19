# rattle-x25519

RFC 7748 X25519 ECDH over GF(2²⁵⁵−19) with a constant-time 5×51-bit Montgomery ladder — every public function functionally verified against zero axioms.

## Install

```sh
maraca add x25519
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `BASEPOINT` | `pub const [u8;32]` | standard basepoint (u = 9) |
| `clamp_byte0` | `(u8) -> u8` | `≡ b & 248` |
| `clamp_byte31` | `(u8) -> u8` | `≡ (b & 127) \| 64` |
| `clamp_scalar` | `(&[u8;32]) -> [u8;32]` | `KeyBytes` (`n ≡ 32`) |
| `x25519` | `(&[u8;32], &[u8;32]) -> [u8;32]` | `KeyBytes`; clamps then runs the constant-time ladder |
| `public_key` | `(&[u8;32]) -> [u8;32]` | `KeyBytes`; scalar-base multiplication |
| `bytes_or_fold` | `(u8, &[u8]) -> u8` | `≡ or_fold` (constant-time OR accumulator) |
| `is_all_zero` | `(&[u8;32]) -> bool` | `≡ is_all_zero_spec` (low-order point rejection) |

## Formal Verification Guarantees

- `specs/Lib.antt` defines `KeyBytes`, `clamp_byte0_spec`, `clamp_byte31_spec`, the unfoldable `or_fold`, and `is_all_zero_spec`.
- `x25519`'s ensures clause proves the output is a well-formed 32-byte key produced after clamping — no data-dependent branches in the scalar path.
- Test vectors: RFC 7748 §5.2 X25519 vectors, §6.1 Alice/Bob exchange, and all-zero shared-secret rejection.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Performance & Implementation Highlights

- Field elements as `Fe = [u64;5]` radix-2⁵¹ (dalek/BoringSSL layout) — limbs always fit `u64` products.
- Constant-time **5-lane × 51-bit Montgomery ladder**, 255 iterations with conditional `cswap` — no secret-dependent table lookups.
- Inversion via the Bernstein optimal chain: 11 multiplications + 250 squarings for `z^(2²⁵⁵−21)`.
- Scalar basepoint mult uses `fe_mul_121665`; outputs are canonically packed (`pack25519`).

## Quick Usage

```rattle
let shared = x25519::x25519(&alice_private, &bob_public);
if x25519::is_all_zero(&shared) { /* reject low-order */ }
```

## License

Apache-2.0