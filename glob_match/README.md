# glob_match

Formally verified, zero-ReDoS O(P·T) backward dynamic-programming wildcard glob matcher (`*`, `?`) with glob escaper and prefix/suffix matcher. Machine-checked equivalent to the nondeterministic existential-suffix spec.

| | |
|---|---|
| Verification | **100% `full_spec` (6/6)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (10/10, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; guaranteed O(P·T) time, O(T) memory — immune to catastrophic backtracking |

## Install

```sh
maraca add glob_match
```

```toml
[dependencies]
glob_match = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Wildcard byte is `*` (42) or `?` (63). Escape byte is `\\` (92).

| Function | Proven property |
|---|---|
| `has_wildcard(pat) -> bool` | equals `has_wildcard_spec`: true iff any byte is `*` or `?` |
| `is_literal(pat) -> bool` | equals `is_literal_spec`: `!has_wildcard` |
| `literal_prefix_len(pat) -> usize` | equals `literal_prefix_len_spec`: index of first wildcard, or `len(pat)` |
| `escape_glob(text) -> Vec<u8>` | equals `escape_glob_spec`: every `*`, `?`, `\` prefixed with `\` |
| `match_glob(pat, text) -> bool` | equals `glob_match_spec`: backward DP equivalent to existential-suffix `any_suffix`; `*` matches 0+ bytes, `?` matches 1 byte, otherwise exact equality |
| `match_prefix_suffix(pre, suf, text) -> bool` | equals `match_prefix_suffix_spec`: `len(pre) + len(suf) ≤ len(text)` and exact prefix & suffix slice equality (non-overlapping) |

## Usage

```rust
use glob_match::{escape_glob, literal_prefix_len, match_glob, match_prefix_suffix};

assert!(match_glob(b"*.txt", b"readme.txt"));
assert!(match_glob(b"src/*.c", b"src/main.c"));
assert!(!match_glob(b"src/*.c", b"src/"));
assert!(match_glob(b"a?c", b"axc"));

// Adversarial ReDoS pattern: finishes in microseconds thanks to O(P*T) DP
let text100 = [b'a'; 100];
assert!(!match_glob(b"*a*a*a*a*a*a*a*a*b", &text100));

assert_eq!(escape_glob(b"a*b?").as_slice(), b"a\\*b\\?");
assert_eq!(literal_prefix_len(b"file?.txt"), 4);

assert!(match_prefix_suffix(b"pre", b"suf", b"prefixsuf"));
assert!(!match_prefix_suffix(b"abc", b"xyz", b"abxyz")); // overlapping
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (10/10)
maraca audit                       # 100% full_spec (6/6), 0 axioms, 0 proof holes
```