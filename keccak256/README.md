# `keccak256`

Fast, zero-dependency, **100% end-to-end mathematically spec-verified (`7/7 full_spec`)** Ethereum Keccak-256 and FIPS 202 SHA3-256 sponge hash library for Rattle.

## What Is Formally Proved (`0` axioms, `0` proof holes)

Every public function is `#[total]` (memory-safe, panic-free, terminating) and proved **bit-for-bit identical** to the complete formal FIPS 202 / Keccak specification in `specs/Lib.antt` — from single-round θ/ρ/π/χ/ι all the way through arbitrary-length multi-block sponge absorption, `pad10*1` padding, and digest squeezing:

| Function | Machine-Checked Theorem |
|---|---|
| `keccak_round` | `result ≡ keccak_round_spec s rc` (exact θ, ρ, π, χ, ι over 25 `u64` lanes) |
| `keccak_f1600` | `state.new ≡ keccak_f1600_spec state.old` (exact 24-round FIPS 202 permutation) |
| `keccak256` | `result ≡ keccak256_spec input` (exact multi-block sponge with `0x01` pad10*1) |
| `sha3_256` | `result ≡ sha3_256_spec input` (exact FIPS 202 SHA3-256 sponge with `0x06` pad10*1) |
| `keccak256_two` | `result ≡ keccak256_spec (a ++ b)` (exact concatenation hash) |
| `eth_address_from_pubkey` | `result ≡ eth_address_spec pk` (exact `drop 12 (keccak256_spec pk)`) |
| `ct_eq_32` | `a ≡ b → result ≡ true` and `result ≡ true → BytesEq32 a b` (exact biconditional) |

## Usage

```toml
[dependencies]
keccak256 = "0.1.0"
```

```rust
use keccak256::{keccak256, sha3_256, keccak256_two, eth_address_from_pubkey, ct_eq_32};

let h = keccak256(b"abc");
let s = sha3_256(b"abc");
let pair = keccak256_two(b"hello", b"world");
assert!(ct_eq_32(&pair, &keccak256(b"helloworld")));
```

## License

Apache-2.0
