# huffman

Formally verified Canonical Huffman coding (RFC 1951 / HPACK / Zstd): Kraft-inequality prefix-free validator, canonical codebook builder, and exact bitstream encoder/decoder. All 8 public functions are `#[total]` and proved bit-for-bit equal to the exact RFC 1951 specs in `specs/Lib.antt`.

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — every public function proved equal to its exact spec |
| Axioms / proof holes | **0 / 0** (`maraca verify`: VERIFIED, 1 test passed) |
| Proof mutation kill rate | **100%** (10/10 mutants killed, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; all functions `#[total]` |

## Install

```sh
maraca add huffman
```

```toml
[dependencies]
huffman = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Bit widths pinned to `MAX_BITS = 15`; Kraft sum normalized to `KRAFT_LIMIT = 32768` (2¹⁵) fixed point.

| Function | Proven property |
|---|---|
| `kraft_sum(lens: &[u8]) -> u32` | ≡ `kraft_sum_spec`: exact fixed-point Kraft sum `Σ 2^(15 − lᵢ)` over valid lengths |
| `kraft_valid(lens: &[u8]) -> bool` | ≡ `kraft_valid_spec`: every length ≤ 15 and `0 < Σ 2^(−lᵢ) ≤ 1` |
| `kraft_complete(lens: &[u8]) -> bool` | ≡ `kraft_complete_spec`: complete Kraft tree, `Σ 2^(15 − lᵢ) == 2¹⁵` |
| `build_canonical_codes(lens: &[u8]) -> Option<Vec<u32>>` | ≡ `build_canonical_codes_spec`: exact RFC 1951 §3.2.2 code assignment (MSB-first); `None` iff Kraft violated; output length ≡ input length |
| `emit_code_bits(code: u32, bit_len: u8) -> Vec<u8>` | ≡ `emit_code_bits_go`: exact `bit_len` (≤ 15) MSB-first bit emission |
| `encode_symbols(lens: &[u8], syms: &[usize]) -> Option<Vec<u8>>` | ≡ `encode_symbols_spec`: concatenated canonical codeword bitstream; `None` on bad `lens` or out-of-range/zero-length symbol |
| `decode_one(lens: &[u8], codes: &[u32], bits: &[u8], pos: usize) -> Option<(usize, usize)>` | ≡ `decode_one_spec`: first prefix match within 15 bits, with proven strictly-forward `pos < next`, `next ≤ bits.len()` |
| `decode_symbols(lens: &[u8], bits: &[u8]) -> Option<Vec<usize>>` | ≡ `decode_symbols_spec`: full greedy prefix decode; `None` on truncated/invalid bits |

## Usage

```rust
use huffman::{build_canonical_codes, decode_symbols, encode_symbols, kraft_complete, kraft_valid};

// Official RFC 1951 §3.2.2 example: symbols A..H
let lens: [u8; 8] = [3, 3, 3, 3, 3, 2, 4, 4];
assert!(kraft_valid(&lens) && kraft_complete(&lens));
assert_eq!(build_canonical_codes(&lens).unwrap().as_slice(), &[2, 3, 4, 5, 6, 0, 14, 15]);

// Over-subscribed lengths violate Kraft
let bad: [u8; 3] = [1, 1, 1];
assert!(!kraft_valid(&bad));
assert_eq!(build_canonical_codes(&bad), None);

// Exact 25-bit encode + decode round-trip of "FAGHBCDE"
let msg: [usize; 8] = [5, 0, 6, 7, 1, 2, 3, 4];
let bits = encode_symbols(&lens, &msg).unwrap();
assert_eq!(bits.len(), 25);
assert_eq!(decode_symbols(&lens, bits.as_slice()).unwrap().as_slice(), msg.as_slice());
```

## Verify

```sh
maraca audit --mutate   # 100% full_spec (8/8), 0 axioms, 0 holes, 10/10 mutants killed
maraca verify           # VERIFIED ✔ — 1 test passed, 0 proof holes
```