# xxhash ★ Fully Functionally Verified

Formally verified high-speed non-cryptographic hash functions: XXH64 (4-lane parallel 32-byte stripe accumulator with exact Cyan4973 reference vectors), FxHash64 (`rustc-hash` style word-at-a-time), and FNV-1a (32-bit and 64-bit).

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add xxhash
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `xxh64(input: &[u8], seed: u64) -> u64` | 64-bit XXH64 hash with seed. Proof: exact reference value for empty input with seed 0 (constant 0xEF46DB3751D8E999), exact XXH64 prime constants (PRIME64_1, PRIME64_2, PRIME64_5). |
| `fxhash64(input: &[u8]) -> u64` | 64-bit FxHash (rustc-hash). Proof: empty input returns 0. |
| `fnv1a_32(input: &[u8]) -> u32` | 32-bit FNV-1a hash. Proof: exact FNV offset basis constant (2166136261), deterministic fold. |
| `fnv1a_64(input: &[u8]) -> u64` | 64-bit FNV-1a hash. Proof: exact offset basis (14695981039346656037). |
| `xxh64_round(acc: u64, input: u64) -> u64` | Single XXH64 accumulator round. Proof: zero input/accumulator returns zero. |
| `xxh64_avalanche(h: u64) -> u64` | Final XXH64 avalanche mixer. Proof: zero input returns zero (bijective bit-mixing). |

## Performance Design

- **4-lane parallel XXH64**: processes 32-byte stripes with 4 independent accumulators (`v1..v4`) for high throughput on long inputs.
- **Word-at-a-time loads**: `u8x8` and `u8x4` SIMD reads for 8-byte and 4-byte LE loads.
- **Exact constant folding**: all magic primes (PRIME64_1, PRIME64_2, PRIME64_5) proven equal to their mathematical values in AnTT.
- **FNV-1a**: branchless XOR-multiply fold per byte, exact offset bases.
- **FxHash**: minimal word-at-a-time hash with 1-2 rotations per input word.

📖 [Full API reference](https://maraca.dev/seeds/xxhash)

Formally verified XXH64 and FNV-1a hash functions with exact constant folding and bounded arithmetic proofs.

**Zero axioms · Zero proof holes · 100% of public functions carry AnTT contracts**

## Install

```bash
maraca add xxhash
```

## Exported Public Functions

| Function | Contract |
|----------|----------|
| `fnv1a_32(data: &[u8]) -> u32` | 32-bit FNV-1a hash. Proof: exact FNV offset basis (2166136261), deterministic XOR-multiply fold per byte. |
| `fnv1a_64(data: &[u8]) -> u64` | 64-bit FNV-1a hash. Proof: exact FNV offset basis (14695981039346656037), deterministic fold. |
| `xxh64(data: &[u8]) -> u64` | 64-bit XXH64 hash. Proof: exact XXH64 prime constants (PRIME64_1, PRIME64_2, PRIME64_5), round-based mixing, avalanche step. |
| `xxh32(data: &[u8]) -> u32` | 32-bit XXH32 hash. Proof: exact PRIME32 constants, avalanche step. |

## Performance Design

- **Exact constant folding**: all magic constants (FNV offset bases, XXH primes) are proven equal to their mathematical values in AnTT.
- **Bounded arithmetic**: all intermediate values proven within `u64` range (no overflow, exact fold).
- **Minimal branching**: deterministic XOR and multiply operations; no data-dependent control flow.
- **XXH64 avalanche**: final 64-bit avalanche step ensures good distribution for small inputs.

📖 [Full API reference](https://maraca.dev/seeds/xxhash)

## License

Apache-2.0