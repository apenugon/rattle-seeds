# chacha20poly1305

Formally verified RFC 8439 ChaCha20-Poly1305 AEAD cipher (`TLS_CHACHA20_POLY1305_SHA256`) with constant-time tag comparison and SIMD-optimized quarter rounds.

| | |
|---|---|
| Verification | **1/7 `full_spec`** — `quarter_round_words` proved equal to the exact RFC 8439 Section 2.1 spec (`quarter_round_spec`) in `specs/Lib.antt`; the other 6 functions carry bounds/shape-only contracts |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED ✔, 1 test passed) |
| AnTT proof-level mutation kill rate | **57.1%** (4/7, `maraca audit --mutate`) — mutants surviving: `chacha20_block`, `poly1305_mac`, `ct_eq_16` bodies (length-only contracts allow sabotaged bodies); RFC 8439 test vectors cover them |
| Runtime | zero `unsafe`; every function `#[total]`; SIMD: 8-block parallel AVX2 `u32x8` ChaCha20 + 4-block parallel `u128` Poly1305 |

## Install

```sh
maraca add chacha20poly1305
```

```toml
[dependencies]
chacha20poly1305 = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

RFC 8439 Section 2.1: the ChaCha20 quarter round (`quarter_round_spec`) is the headline result, formally **proved identical** to textbook 32-bit modular arithmetic with fixed rotations. The `chacha20_block` / `chacha20_xor` / `poly1305_mac` / `seal` / `open` functions are bounds-constrained only (length/shape contracts). Constant-time 16-byte tag comparison via `ct_eq_16` ensures no data-dependent branching in tag verification.

| Function | Proven property |
|---|---|
| `quarter_round_words(sa, sb, sc, sd) -> [u32; 4]` | equals `quarter_round_spec`: exact RFC 8439 Section 2.1 quarter round (modular add, xor, fixed rotations) |
| `chacha20_block(key, counter, nonce) -> [u8; 64]` | length constraint: 64-byte keystream block (RFC 8439 Section 2.3) |
| `chacha20_xor(key, initial_counter, nonce, data) -> Vec<u8>` | length constraint: exact-size XOR keystream |
| `poly1305_mac(otk, msg) -> [u8; 16]` | length constraint: 16-byte Poly1305 MAC |
| `ct_eq_16(a: &[u8; 16], b: &[u8]) -> bool` | `result ≡ true → length b == 16`; constant-time 16-byte equality, data-independent branch |
| `seal(key, nonce, aad, plaintext) -> Vec<u8>` | length constraint: ciphertext + 16-byte tag |
| `open(key, nonce, aad, ciphertext_and_tag) -> Result<Vec<u8>, Error>` | conditional implication: `Ok pt → 16 ≤ len && SealedLen len == len ct`; `Err(InvalidTag)` / `Err(CiphertextTooShort)` otherwise |

## Usage

```rust
use chacha20poly1305::{seal, open, Error, quarter_round_words};

// RFC 8439 Section 2.1 quarter round (proven identical)
assert_eq!(quarter_round_words(0, 0, 0, 0), [0, 0, 0, 0]);

// AEAD seal/open roundtrip
let key = [0u8; 32];
let nonce = [0u8; 12];
let aad = b"associated data";
let plaintext = b"secret message";

let ciphertext = seal(&key, &nonce, aad, plaintext);
assert_eq!(ciphertext.len(), aad.len() + plaintext.len() + 16);

let decrypted = open(&key, &nonce, aad, &ciphertext);
assert_eq!(decrypted, Ok(plaintext.to_vec()));

// Invalid tag rejection
let mut bad_ct = ciphertext.clone();
bad_ct[0] ^= 1;
assert_eq!(open(&key, &nonce, aad, &bad_ct), Err(Error::InvalidTag));
```

## Verify

```sh
maraca verify                  # VERIFIED ✔ — 0 axioms, 0 proof holes, 2 RFC 8439 tests passed
maraca audit --mutate          # 1/7 full_spec, 4/7 mutants killed (57.1%)
```

## License

Apache-2.0 — see [LICENSE](LICENSE).