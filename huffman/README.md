# huffman

Formally verified Canonical Huffman coding (RFC 1951 / HPACK / Zstd): Kraft-inequality prefix-free validator, canonical codebook builder, and exact bitstream encoder/decoder.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact RFC 1951 spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add huffman
```

```toml
[dependencies]
huffman = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Bit widths pinned exactly to the 15-bit canonical limit (`MAX_BITS = 15`), with the Kraft sum normalized to 15-bit fixed point (`KRAFT_LIMIT = 2¹⁵`).

| Function | Proven property |
|---|---|
| `kraft_sum(lens) -> u32` | equals `kraft_sum_spec`: exact fixed-point Kraft sum `Σ 2^(15 − lᵢ)` over valid lengths |
| `kraft_valid(lens) -> bool` | equals `kraft_valid_spec`: `true` iff every length is `0` or `≤ 15` and `Σ 2^(−lᵢ) ≤ 1` |
| `kraft_complete(lens) -> bool` | equals `kraft_complete_spec`: `true` iff `lens` forms a complete Kraft tree (`Σ 2^(15 − lᵢ) == 2¹⁵`) |
| `build_canonical_codes(lens) -> Option<Vec<u32>>` | equals `build_canonical_codes_spec`: exact RFC 1951 §4.2 code assignment (MSB-first), `None` iff Kraft violated; output length ≡ input length |
| `emit_code_bits(code, bit_len) -> Vec<u8>` | equals `emit_code_bits_go`: exact `bit_len` MSB-first bit emission |
| `encode_symbols(lens, syms) -> Option<Vec<u8>>` | equals `encode_symbols_spec`: concatenated canonical codeword bitstream; `None` on bad `lens` or out-of-range/unused symbols |
| `decode_one(lens, codes, bits, pos) -> Option<(usize, usize)>` | equals `decode_one_spec`: first prefix match within 15 bits, with proven strictly-forward `pos < next` and `next ≤ bits.len()` |
| `decode_symbols(lens, bits) -> Option<Vec<usize>>` | equals `decode_symbols_spec`: full greedy prefix decode; `None` on truncated or invalid bits |

## Usage

```rust
use huffman::{build_canonical_codes, decode_symbols, encode_symbols, kraft_complete, kraft_valid};

// Official RFC 1951 §3.2.2 example: symbols A..H
let lens: [u8; 8] = [3, 3, 3, 3, 3, 2, 4, 4];
assert!(kraft_valid(&lens) && kraft_complete(&lens));
assert_eq!(build_canonical_codes(&lens).unwrap().as_slice(), &[2, 3, 4, 5, 6, 0, 14, 15]);

// Over-subscribed lengths violate Kraft: build returns None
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
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```