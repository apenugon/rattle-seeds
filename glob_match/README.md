# `glob_match`

Formally verified, **zero-ReDoS O(P·T)** dynamic-programming wildcard glob matcher (`*`, `?`), glob escaper, and prefix/suffix matcher for Rattle.

## Highlights

- **6/6 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`100.0%` proof-mutation kill rate** via `maraca shake --mutate`).
- **Backward DP mathematically proved equivalent to the nondeterministic recursive glob spec:**
  - `match_glob(pat, text)` executes in guaranteed `O(P·T)` time and `O(T)` memory (immune to catastrophic backtracking / ReDoS, even on `*a*a*a*a*a*a*a*a*b` over 100 `'a'`s!) and is machine-checked by AnTT to equal `glob_match_spec pat.now text.now` — defined directly via the existential-suffix combinator `any_suffix`.
  - `has_wildcard`, `is_literal`, `literal_prefix_len`, `escape_glob`, and `match_prefix_suffix` all carry exact value-level specs in `specs/Lib.antt`.

## Quick Start

```toml
# maraca.toml
[dependencies]
glob_match = "0.1.0"
```

```rust
use glob_match::{escape_glob, match_glob};

assert!(match_glob(b"src/*.rt", b"src/lib.rt"));
assert!(!match_glob(b"*a*a*a*a*a*a*a*a*b", &[b'a'; 100]));
assert_eq!(escape_glob(b"a*b?").as_slice(), b"a\\*b\\?");
```
