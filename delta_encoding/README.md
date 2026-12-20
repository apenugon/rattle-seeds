# delta_encoding

Formally verified time-series and columnar compression primitives: ZigZag64, 1st-order delta, 2nd-order delta-of-delta (TSDB/Gorilla), Frame-of-Reference, and Run-Length Encoding.

| | |
|---|---|
| Verification | **100% `full_spec` (10/10)** — every public function proved bit-for-bit equal to the exact modular-arithmetic spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add delta_encoding
```

```toml
[dependencies]
delta_encoding = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

All arithmetic pinned exactly to `u64` wrap-around semantics (`add64` / `sub64` mod 2⁶⁴); ZigZag mapped from the unbounded mathematical `ℤ`.

| Function | Proven property |
|---|---|
| `zigzag_encode(x) -> u64` | equals `zigzag_encode_spec`: exact `2x` / `−2x−1` mapping over `ℤ`, wrap-safe at `i64::MIN/MAX` |
| `zigzag_decode(u) -> i64` | equals `zigzag_decode_spec`: exact inverse over the full `i64` range |
| `delta_encode(xs) -> Vec<u64>` | equals `delta_encode_spec`: first element kept, rest mod-2⁶⁴ first differences |
| `delta_decode(deltas) -> Vec<u64>` | equals `delta_decode_spec`: exact inverse prefix-sum |
| `dod_encode(xs) -> Vec<u64>` | equals `dod_encode_spec`: mod-2⁶⁴ second differences (delta-of-delta, Gorilla timestamps) |
| `dod_decode(deltas) -> Vec<u64>` | equals `dod_decode_spec`: exact inverse double prefix-sum |
| `for_encode(xs) -> (u64, Vec<u64>)` | equals `for_encode_spec`: `(min, x − min)` offsets for every element |
| `for_decode(base, offsets) -> Vec<u64>` | equals `for_decode_spec`: exact `base + offset` reconstruction |
| `rle_encode(input) -> Vec<u8>` | equals `rle_encode_spec`: exact `[count, byte]` pair runs, max run 255 |
| `rle_decode(encoded) -> Option<Vec<u8>>` | equals `rle_decode_spec`: `Some(data)` iff well-formed even-length pairs with non-zero counts |

## Usage

```rust
use delta_encoding::{delta_decode, delta_encode, dod_decode, dod_encode, for_decode, for_encode, rle_decode, rle_encode, zigzag_decode, zigzag_encode};

// ZigZag64 exact canonical values
assert_eq!(zigzag_encode(0), 0);
assert_eq!(zigzag_encode(-1), 1);
assert_eq!(zigzag_decode(zigzag_encode(i64::MIN)), i64::MIN);

// Periodic timestamps (Gorilla case): delta and delta-of-delta
let ts: [u64; 5] = [1_700_000_000, 1_700_000_060, 1_700_000_120, 1_700_000_180, 1_700_000_240];
assert_eq!(delta_encode(&ts).as_slice(), &[1_700_000_000, 60, 60, 60, 60]);
assert_eq!(dod_encode(&ts).as_slice(), &[1_700_000_000, 60, 0, 0, 0]);
assert_eq!(dod_decode(&dod_encode(&ts)).as_slice(), ts.as_slice());

// Frame-of-Reference and RLE
let vals: [u64; 4] = [1005, 1002, 1010, 1002];
let (base, offs) = for_encode(&vals);
assert_eq!(base, 1002);
assert_eq!(for_decode(base, offs.as_slice()).as_slice(), vals.as_slice());

assert_eq!(rle_encode(b"AAAABBBCCD").as_slice(), &[4, b'A', 3, b'B', 2, b'C', 1, b'D']);
assert!(rle_decode(&[1, b'A', 2]).is_none());  // odd length
assert!(rle_decode(&[0, b'A']).is_none());     // zero run rejected
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (10/10)
maraca audit                       # 100% full_spec (10/10), 0 axioms, 0 proof holes
```