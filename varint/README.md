# varint

**100% mathematically spec-verified** Protobuf / WebAssembly / SQLite unsigned LEB128 and ZigZag signed varint codec for Rattle — zero `unsafe`, zero axioms, zero proof holes, and **100.0%** AnTT proof-level mutants killed.

## Verification Certificate

- **Version:** `0.1.0` (zero dependencies)
- **Spec compliance:** `7/7 full_spec ★` (`0 axioms`, `0 proof holes`, `0 unproved modules`)
- **Proof-level mutation testing:** `100.0%` mutants killed via `maraca shake --mutate`
- **Strictness:** Rejects empty input, truncated continuation bytes, >10-byte streams, and 10th-byte `u64` overflow (`payload > 1`).

## What Is Mathematically Proved (`specs/Lib.antt`)

| Function | Machine-Checked Spec |
|---|---|
| `zigzag_encode_i64(n) -> u64` | `result ≡ zigzag_encode_spec n` (`0 -> 0, -1 -> 1, 1 -> 2, i64::MIN -> u64::MAX`) |
| `zigzag_decode_i64(u) -> i64` | `result ≡ zigzag_decode_spec u` (exact inverse of `zigzag_encode_i64`) |
| `encoded_len_u64(v) -> usize` | `result ≡ encoded_len_spec v`, `1 ≤ result ≤ 10` |
| `encode_u64(v) -> Vec<u8>` | `result ≡ leb128_encode_spec v` (minimal 7-bit LEB128 encoding) |
| `decode_u64(bs) -> Option<(u64, usize)>` | `result ≡ leb128_decode_spec bs.now` (strict decoder returning value & bytes consumed) |
| `encode_i64(n) -> Vec<u8>` | `result ≡ encode_i64_spec n` (ZigZag + LEB128) |
| `decode_i64(bs) -> Option<(i64, usize)>` | `result ≡ decode_i64_spec bs.now` (LEB128 + ZigZag) |

## Usage

Current version `0.1.0`. Exact `maraca.toml` dependency snippet (`[dependencies]` is empty — zero deps):

```toml
[dependencies]
varint = "^0.1.0"
```

```rust
use varint::{encode_u64, decode_u64, encode_i64, decode_i64};

let buf = encode_u64(300);
assert_eq!(buf.as_slice(), &[0xac, 0x02]);
assert_eq!(decode_u64(&buf), Some((300, 2)));
assert_eq!(decode_i64(&encode_i64(-1)), Some((-1, 1)));
```
