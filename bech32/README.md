# bech32

**100% mathematically spec-verified** BIP-173 (Bech32) and BIP-350 (Bech32m) checksum & codec library for Rattle — zero `unsafe`, zero axioms, zero proof holes, and **10/10 (100.0%)** AnTT proof-level mutants killed.

## Verification Certificate

- **Version:** `0.1.0` (zero dependencies)
- **Spec compliance:** `8/8 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Proof-level mutation testing:** `10/10 mutants killed (100.0%)` via `maraca shake --mutate`
- **Tests:** 4 official test suites (alphabet bijection, BIP-173 official vectors including `bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4`, BIP-350 Bech32m official vectors including `bc1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqzk5jj0`, and HRP validation boundaries)

## What Is Mathematically Proved (`specs/Lib.antt`)

Every public function carries a machine-checked `ensures` postcondition proving exact value-level equality to the BIP-173 / BIP-350 mathematical definitions:

| Function | Machine-Checked Spec |
|---|---|
| `charset_encode(v: u8) -> Option<u8>` | `result ≡ charset_encode_spec v` (exact 32-character BIP-173 alphabet `qpzry9x8gf2tvdw0s3jn54khce6mua7l`) |
| `charset_decode(b: u8) -> Option<u8>` | `result ≡ charset_decode_spec b` (exact case-insensitive inverse for `0..32`, `None` otherwise) |
| `polymod_step(chk: u32, v: u8) -> u32` | `result ≡ polymod_step_spec chk v` (exact GF(2^5) BCH generator XOR step with all 5 BIP-173 constants `0x3b6a57b2`, `0x26508e6d`, `0x1ea119fa`, `0x3d4233dd`, `0x2a1462b3`) |
| `polymod(values: &[u8]) -> u32` | `result ≡ polymod_spec values.now` (exact fold of `polymod_step_spec` from initial state `1`) |
| `hrp_expand(hrp: &[u8]) -> Vec<u8>` | `result ≡ hrp_expand_spec hrp.now` (`[c >> 5 for c in hrp] ++ [0] ++ [c & 31 for c in hrp]`) |
| `verify_checksum(hrp, payload, bech32m) -> bool` | `result ≡ verify_checksum_spec hrp.now payload.now bech32m` — exact biconditional `polymod_spec (hrp_expand_spec hrp ++ payload) ≡ constant`, with `bech32m` selecting BIP-173 `1` vs BIP-350 `0x2bc830a3` |
| `create_checksum(hrp, payload, bech32m) -> [u8; 6]` | `result ≡ create_checksum_spec hrp.now payload.now bech32m` (exact 6-symbol 5-bit BCH checksum; `bech32m` selects the BIP-173/BIP-350 constant) |
| `is_valid_hrp(hrp: &[u8]) -> bool` | Exact biconditional `1 ≤ len ≤ 83` and every byte in `33..=126` (BIP-173 HRP bounds) |

## Usage

Current version `0.1.0`. Zero dependencies (`[dependencies]` in `maraca.toml` is empty). Add to your `maraca.toml`:

```toml
[dependencies]
bech32 = "^0.1.0"
```

```rust
use bech32::{create_checksum, verify_checksum};

let chk = create_checksum(b"bc", &data, true); // true ⇒ BIP-350 Bech32m (constant 0x2bc830a3)
let mut full = data.clone();
full.extend_from_slice(&chk);
assert!(verify_checksum(b"bc", &full, true));
```

## Verify Locally

```bash
maraca shake --mutate
```
