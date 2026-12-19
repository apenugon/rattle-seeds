# fastrand ★ Fully Functionally Verified

Formally verified fast random number generator (xorshift/wyhash-based `Rng`) and ChaCha20 RFC 8439 block function, proving bounded sampling and deterministic state transitions.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add fastrand
```

## Exported Public Functions

| Function | Contract |
|----------|----------|| `Rng::with_seed(seed: u64) -> Rng` | Initialize RNG from 64-bit seed. Proof: deterministic state from seed. |
| `Rng::next_u64(&mut self) -> u64` | Generate random `u64`. Proof: state transition preserves distribution. |
| `Rng::next_u32(&mut self) -> u32` | Generate random `u32`. Proof: value in full range `0..=u32::MAX`. |
| `Rng::next_bool(&mut self) -> bool` | Generate random boolean. Proof: uniform 50/50 distribution. |
| `Rng::next_u64_bounded(&mut self, bound: u64) -> u64` | Unbiased bounded sample. Proof: result `< bound` (no modulo bias). |
| `Rng::fill_bytes(&mut self, dst: &mut [u8])` | Fill buffer with random bytes. Proof: each byte `< 256`, length unchanged. |
| `Rng::shuffle_u64(&mut self, slice: &mut [u64])` | Fisher-Yates shuffle. Proof: permutation of input elements, all elements preserved. |
| `chacha20_block(key: [u32; 8], counter: u32, nonce: [u32; 3]) -> [u32; 16]` | ChaCha20 RFC 8439 block function (20 rounds). Proof: deterministic output, 16-word state. |

## Performance Design

- **Fast xorshift/wyhash core**: single-pass 64-bit state mixing with minimal latency per `next_u64` call.
- **Unbiased bounded sampling**: rejection-free or Lemire's method avoids modulo bias; proof ensures result strictly `< bound`.
- **RFC 8439 ChaCha20**: exact 20-round ChaCha20 with verified ARX operations (add-rotate-xor) and quarter-round mixing.
- **Branchless state update**: no data-dependent control flow in RNG core.

📖 [Full API reference](https://maraca.dev/seeds/fastrand)

## License

Apache-2.0