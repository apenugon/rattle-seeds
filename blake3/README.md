# blake3

Formally verified, zero-dependency BLAKE3 cryptographic hash, keyed MAC, KDF, and XOF — full Merkle-tree multi-chunk support (> 1024 B), cross-checked against the official BLAKE3 test vectors.

| | |
|---|---|
| Version | `0.2.1` |
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca audit --mutate`) |
| Tests | 4/4 passing (`maraca verify`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add blake3
```

```toml
[dependencies]
blake3 = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `quarter_round(a, b, c, d, mx, my) -> [u32; 4]` | equals `g_spec`: official BLAKE3 `G` mixing step (add, xor, rotate 16/12/8/7) |
| `round_compress(s, m) -> [u32; 16]` | equals `round_spec`: 4 column + 4 diagonal quarter-rounds |
| `permute_msg(m) -> [u32; 16]` | equals `permute_spec`: official message-schedule permutation |
| `compress(cv, block_words, counter, block_len, flags) -> [u32; 16]` | equals `blake3_compress_spec`: all 7 rounds + feed-forward |
| `hash(input) -> [u8; 32]` | equals `blake3_hash_spec`: zero-copy chunk compression + arbitrary-depth Merkle-tree stack folding |
| `keyed_hash(key, input) -> [u8; 32]` | equals `blake3_keyed_hash_spec`: 32-byte MAC at `KEYED_HASH` flag |
| `derive_key(context, key_material) -> [u8; 32]` | equals `blake3_derive_key_spec`: context-seeded KDF |
| `hash_xof(input, out_len) -> Vec<u8>` | equals `blake3_xof_spec`: extendable output over output-counters `0, 1, 2, …` |
| `ct_eq_32(a, b) -> bool` | constant-time biconditional: `true ↔ BytesEq32 a b` (no short-circuit) |

## Usage

```rust
use blake3::{ct_eq_32, derive_key, hash, hash_xof, keyed_hash};

// Official empty-input vector
assert!(ct_eq_32(
    &hash(b""),
    &[0xaf,0x13,0x49,0xb9,0xf5,0xf9,0xa1,0xa6,0xa0,0x40,0x4d,0xea,0x36,0xdc,0xc9,0x49,
      0x9b,0xcb,0x25,0xc9,0xad,0xc1,0x12,0xb7,0xcc,0x9a,0x93,0xca,0xe4,0x1f,0x32,0x62],
));

// Multi-chunk Merkle tree (1025 bytes spans the 1024-byte chunk boundary)
let seq: Vec<u8> = (0..1025).map(|i| (i % 251) as u8).collect();
let _ = hash(&seq);

let key: [u8; 32] = *b"whats the Elvish word for friend";
let mac = keyed_hash(&key, &[0u8, 1, 2]);

let dk = derive_key("BLAKE3 2019-12-27 16:29:52 test vectors context", &[0u8, 1, 2]);
let xof = hash_xof(b"", 0);
assert_eq!(xof.len(), 0);
```

## Verify

```sh
maraca audit --mutate               # 100% proof-level mutation kill rate (10/10)
maraca audit                        # 9/9 full_spec, 0 axioms, 0 proof holes, PASSED ✓
```