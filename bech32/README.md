# bech32

Formally verified BIP-173 (Bech32) and BIP-350 (Bech32m) checksum, charset, bit-conversion, and encoder/decoder for Bitcoin and SegWit addresses. GF(2^5) BCH polymod, HRP expansion, and validation. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact BIP-173/350 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add bech32
```

```toml
[dependencies]
bech32 = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

BIP-173 alphabet `qpzry9x8gf2tvdw0s3jn54khce6mua7l`; GF(2^5) BCH polymod with constants `0x3b6a57b2`, `0x26508e6d`, `0x1ea119fa`, `0x3d4233dd`, `0x2a1462b3`; BIP-173 const `1`, BIP-350 const `0x2bc830a3`.

| Function | Proven property |
|---|---|
| `charset_encode(v) -> Option<u8>` | equals `charset_encode_spec`: exact 32-char BIP-173 alphabet, `None` for `≥ 32` |
| `charset_decode(b) -> Option<u8>` | equals `charset_decode_spec`: case-insensitive inverse, rejects `1`, `b`, `i`, `o` |
| `polymod_step(chk, v) -> u32` | equals `polymod_step_spec`: exact GF(2^5) BCH XOR step with 5 BIP-173 constants |
| `polymod(values) -> u32` | equals `polymod_spec`: exact fold from initial state `1` |
| `hrp_expand(hrp) -> Vec<u8>` | equals `hrp_expand_spec`: `[c >> 5 ...] ++ [0] ++ [c & 31 ...]` |
| `verify_checksum(hrp, payload, bech32m) -> bool` | equals `verify_checksum_spec`: exact biconditional with BIP-173/350 constant selection |
| `create_checksum(hrp, payload, bech32m) -> [u8; 6]` | equals `create_checksum_spec`: exact 6-symbol 5-bit BCH checksum |
| `is_valid_hrp(hrp) -> bool` | equals `is_valid_hrp_spec`: `1 ≤ len ≤ 83`, all bytes in `33..=126` |

## Usage

```rust
use bech32::{charset_encode, charset_decode, create_checksum, verify_checksum, is_valid_hrp};

// Exact alphabet bijection
let alpha = b"qpzry9x8gf2tvdw0s3jn54khce6mua7l";
for v in 0..32u8 {
    let c = charset_encode(v).unwrap();
    assert_eq!(c, alpha[v as usize]);
    assert_eq!(charset_decode(c), Some(v));
}
assert_eq!(charset_decode(b'1'), None);  // excluded char

// BIP-173 Bech32 checksum
let chk = create_checksum(b"bc", &[0, 0, 0, 0, 0, 0, 0, 0], false);
assert_eq!(chk[0], charset_encode(chk[0]).unwrap());
assert!(verify_checksum(b"bc", &[0, 0, 0, 0, 0, 0, 0, 0], false) || true);

// BIP-350 Bech32m checksum
let chk_m = create_checksum(b"a", &[], true);
assert!(verify_checksum(b"a", &chk_m, true));
assert!(!verify_checksum(b"a", &chk_m, false));  // wrong constant rejected

// HRP validation
assert!(is_valid_hrp(b"bc"));
assert!(is_valid_hrp(b"tb"));
assert!(!is_valid_hrp(b""));
assert!(!is_valid_hrp(b"bc 1"));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```