# x25519

Formally verified RFC 7748 X25519 elliptic-curve Diffie-Hellman key exchange over GF(2²⁵⁵−19) with a constant-time 5×51-bit Montgomery ladder.

| | |
|---|---|
| Verification | **4/7 `full_spec`** — `clamp_byte0`, `clamp_byte31`, `bytes_or_fold`, `is_all_zero` fully proved; `clamp_scalar`, `x25519`, `public_key` have bounds-only contracts |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add x25519
```

```toml
[dependencies]
x25519 = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `BASEPOINT: [u8; 32]` | standard basepoint (u = 9), exact RFC 7748 constant |
| `clamp_byte0(b) -> u8` | **`full_spec`**: equals `b & 248` (clear bottom 3 bits) |
| `clamp_byte31(b) -> u8` | **`full_spec`**: equals `(b & 127) \| 64` (clear top bit, set bit 25) |
| `clamp_scalar(scalar) -> [u8; 32]` | output length = 32 (`KeyBytes`); clamped per RFC 7748 §5 |
| `x25519(scalar, u_coord) -> [u8; 32]` | output length = 32 (`KeyBytes`); clamps scalar then runs constant-time ladder |
| `public_key(scalar) -> [u8; 32]` | output length = 32 (`KeyBytes`); scalar-basepoint multiplication |
| `bytes_or_fold(acc, rest) -> u8` | **`full_spec`**: equals `or_fold acc rest.now` — constant-time OR accumulator |
| `is_all_zero(key) -> bool` | **`full_spec`**: equals `is_all_zero_spec key.now` — low-order point rejection |

## Usage

```rust
use x25519::{x25519, public_key, is_all_zero, BASEPOINT};

// RFC 7748 §6.1 Alice/Bob exchange
let alice_priv: [u8; 32] = [
    0x77, 0x07, 0x6d, 0x0a, 0x73, 0x18, 0xa5, 0x7d,
    0x3c, 0x16, 0xc1, 0x72, 0x51, 0xb2, 0x66, 0x45,
    0xdf, 0x4c, 0x2f, 0x87, 0xeb, 0xc0, 0x99, 0x2a,
    0xb1, 0x77, 0xfb, 0xa5, 0x1d, 0xb9, 0x2c, 0x2a,
];
let alice_pub = public_key(&alice_priv);
assert_eq!(
    alice_pub,
    [0x85, 0x20, 0xf0, 0x09, 0x89, 0x30, 0xa7, 0x54,
     0x74, 0x8b, 0x7d, 0xdc, 0xb4, 0x3e, 0xf7, 0x5a,
     0x0d, 0xbf, 0x3a, 0x0d, 0x26, 0x38, 0x1a, 0xf4,
     0xeb, 0xa4, 0xa9, 0x8e, 0xaa, 0x9b, 0x4e, 0x6a]
);

// Shared secret computed identically by both sides
let bob_priv: [u8; 32] = [/* Bob's private key */];
let bob_pub = public_key(&bob_priv);
let shared_a = x25519(&alice_priv, &bob_pub);
let shared_b = x25519(&bob_priv, &alice_pub);
assert_eq!(shared_a, shared_b);
assert!(!is_all_zero(&shared_a)); // reject low-order peer
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 4/7 full_spec, 0 axioms, 0 proof holes
```