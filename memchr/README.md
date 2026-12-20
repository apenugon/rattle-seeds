# memchr

**100% mathematically spec-verified** (`6/6 full_spec`, `0` axioms, `0` holes, `6/6` proof-level mutants killed = `100.0%`) AVX2 `u8x32` SIMD byte search, reverse search, multi-byte search, byte counting, and substring search (`memmem`) for Rattle.

## Highlights

- **Formally Proved AVX2 128-Byte Unrolled SIMD:** Every search function uses 4×-unrolled `u8x32` loops (`VPCMPEQB` + `VPMOVMSKB` + `TZCNT` / `LZCNT` / `POPCNT`) with zero runtime bounds checks and machine-checked first/last occurrence proofs in AnTT.
- **Exact First & Last Occurrence Specifications:**
  - `memchr`, `memchr2`, `memchr3`: proved to return the **exact first** matching index (every earlier index is non-matching), or `None` iff absent.
  - `memrchr`: proved via `LeadingZeros` + `log2` to return the **exact last** matching index (every later index is non-matching), or `None` iff absent.
  - `count_byte`: proved bit-for-bit equal to recursive `count_occ needle haystack`.
  - `memmem`: Wojciech Muła's 32-way AVX2 first+last byte SIMD filter + Brian Kernighan `mask &= mask - 1` bit-clearing loop, formally proved to return the **exact first** substring occurrence (`take (length needle) (drop idx haystack) ≡ needle`).

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
memchr = "0.2.0"
```

```rust
use memchr::{memchr, memrchr, memchr2, count_byte, memmem};

let hay = b"the quick brown fox jumps over the lazy dog";
assert_eq!(memchr(b'o', hay), Some(12));
assert_eq!(memrchr(b'o', hay), Some(41));
assert_eq!(memchr2(b'x', b'z', hay), Some(18));
assert_eq!(count_byte(b'o', hay), 4);
assert_eq!(memmem(hay, b"fox"), Some(16));
```

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`6/6` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `6/6` mutants killed (`100.0%`) via `maraca shake --mutate` |
| Unit Tests | `2/2` passing |

## Benchmarks (`AMD Ryzen Threadripper PRO 9955WX`, x86_64 Linux, 1 KiB buffers)

| Benchmark | Time |
|---|---|
| `memrchr_1kb` | `1.66 ns/op` |
| `memchr2_1kb` | `2.88 ns/op` |
| `memchr_1kb` | `2.93 ns/op` |
| `count_byte_1kb` | `4.93 ns/op` |
| `memmem_1kb` | `6.11 ns/op` |
| `memchr3_1kb` | `7.30 ns/op` |

## License

Apache-2.0 — see [LICENSE](LICENSE).
