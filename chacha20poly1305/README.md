# rattle-chacha20poly1305

RFC 8439 ChaCha20-Poly1305 AEAD (`TLS_CHACHA20_POLY1305_SHA256`) — AVX2 8-block ChaCha and 4-block parallel Poly1305 — every public function functionally verified against zero axioms.

## Install

```sh
maraca add chacha20poly1305
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `Error` | `CiphertextTooShort \| InvalidTag` | fallible open |
| `quarter_round_words` | `(u32,u32,u32,u32) -> [u32;4]` | `≡ quarter_round_spec` (add32 + rotate_left) |
| `chacha20_block` | `(&[u8;32], u32, &[u8;12]) -> [u8;64]` | `BlockBytes` (`n ≡ 64`) |
| `chacha20_xor` | `(key, counter, nonce, data) -> Vec<u8>` | output length preserved |
| `poly1305_mac` | `(&[u8;32], &[u8]) -> [u8;16]` | `TagBytes` (`n ≡ 16`) |
| `ct_eq_16` | `(&[u8;16], &[u8]) -> bool` | constant-time compare |
| `seal` | `(key, nonce, aad, plaintext) -> Vec<u8>` | `SealedLen` (`n = len + 16`) |
| `open` | `(key, nonce, aad, ciphertext) -> Result<Vec<u8>, Error>` | `16 ≤ len ∧ SealedLen` |

## Formal Verification Guarantees

- `specs/Lib.antt` defines the exact `quarter_round_spec`, `BlockBytes`, `TagBytes`, `SealedLen`, and `diff16` (constant-time inequality) relations.
- Every `pub fn` carries an `ensures` clause in `src/lib.rt` tying it to those specs.
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**
- Test vectors: RFC 8439 §2.5.2 (ChaCha block) and §2.8.2 (AEAD seal/open).

## Performance & Implementation Highlights

- ChaCha20 keystream runs **8 blocks in parallel in `u32x8` AVX2 registers** (512 bytes/pass), using hardware swizzles for the state rotation and a `transpose4x8` to interleave blocks.
- Poly1305 runs **4 blocks in parallel with 3×44-bit limbs in `u128`**, with precomputed `r, r², r³, r⁴ mod 2¹³⁰−5` and zero heap allocation.
- `seal`/`open` are stitched single-pass: the AEAD tag is computed over the ciphertext as it is written straight to the destination.
- Tag comparison is constant-time (`diff16` / `ct_eq_16`).

## Quick Usage

```rattle
let ct = chacha20poly1305::seal(&key, &nonce, &aad, &plaintext);
let pt = chacha20poly1305::open(&key, &nonce, &aad, &ct)?;
```

## License

Apache-2.0