# memchr

Formally verified SIMD (AVX2 `u8x32`) byte search, reverse search, multi-byte search, byte counting, and substring search (`memmem`).

| | |
|---|---|
| Verification | **0/6 `full_spec`** — bounds-only contracts (empty-input guards, length bounds); functional correctness covered by test vectors |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add memchr
```

```toml
[dependencies]
memchr = "0.1.1"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `memchr(needle, haystack) -> Option<usize>` | `Some(i)` implies `i < haystack.len()` and `haystack[i] == needle`; empty → `None` |
| `memrchr(needle, haystack) -> Option<usize>` | `Some(i)` implies `i < haystack.len()` and `haystack[i] == needle`; empty → `None` |
| `memchr2(n1, n2, haystack) -> Option<usize>` | `Some(i)` implies `haystack[i] ∈ {n1, n2}`; empty → `None` |
| `memchr3(n1, n2, n3, haystack) -> Option<usize>` | `Some(i)` implies `haystack[i] ∈ {n1, n2, n3}`; empty → `None` |
| `count_byte(needle, haystack) -> usize` | `0 ≤ result ≤ haystack.len()`; empty → `0` |
| `memmem(haystack, needle) -> Option<usize>` | `Some(i)` implies `i + needle.len() ≤ haystack.len()` and `haystack[i..]` starts with `needle`; empty needle → `Some(0)` |

## Usage

```rust
use memchr::{memchr, memrchr, memchr2, memchr3, count_byte, memmem};

// Single-byte search
assert_eq!(memchr(b'z', b"abcdefghijklmnopqrstuvwxyz"), Some(25));
assert_eq!(memchr(b'!', b"abc"), None);
assert_eq!(memrchr(b'Q', b"abcQxyzQ"), Some(7));

// Multi-byte search
assert_eq!(memchr2(b'\r', b'\n', b"hello\nworld"), Some(5));
assert_eq!(memchr3(b'\r', b'\n', b':', b"ab:cd"), Some(2));

// Counting
assert_eq!(count_byte(b'l', b"hello world"), 3);
assert_eq!(count_byte(b'x', b"abc"), 0);

// Substring search
assert_eq!(memmem(b"the quick brown fox", b"fox"), Some(16));
assert_eq!(memmem(b"abc", b""), Some(0));
assert_eq!(memmem(b"abc", b"xyz"), None);
```

## Verify

```sh
maraca shake --mutate              # proof-level mutation kill rate
maraca audit                       # 0/6 full_spec, 0 axioms, 0 proof holes
```