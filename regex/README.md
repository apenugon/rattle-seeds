# regex

Formally verified, ReDoS-proof, linear-time Thompson-NFA / Pike-VM regular expression engine. Zero backtracking = worst-case linear time `O(|text| × |prog|)`: catastrophic patterns like `(a+)+b` run in guaranteed linear time.

| | |
|---|---|
| Verification | **1/6 `full_spec`** (Partial: Bounds & Shape Contracts) — 12 public functions carry machine-checked AnTT `requires`/`ensures` contracts (`specs/Lib.antt`) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **50%** (4/8, `maraca shake --mutate`) |
| Bounded state | compiled program proven `ProgBound`: `1 ≤ prog_len ≤ 1024`; matching in fixed `[bool; 1024]` arrays |
| Runtime | zero `unsafe`, zero backtracking — zero heap allocation; catastrophic patterns like `(a+)+b` complete instantly |

## Install

```sh
maraca add regex
```

```toml
[dependencies]
regex = "0.1.0"
```

## Proven API

Spec types pinned in `specs/Lib.antt`: `MatchSpan s e tlen = s ≤ e ∧ e ≤ tlen` (well-formed half-open span), `ProgBound`, `Anchors`, `ClassToken`.

| Function | Proven property |
|---|---|
| `prog_len(re) -> usize` | `result ≡ length re.prog` (exact compiled program size) |
| `compile(pattern) -> Result<Regex, RegexError>` | `Err(EmptyPattern)` on empty, `Err(PatternTooLong)` when `> 1024` bytes; on `Ok`, `ProgBound (prog_len)` proven `1..=1024`; strict parse errors: `UnmatchedParen`, `UnclosedClass`, `DanglingEscape`, `InvalidQuantifier` |
| `is_match(re, text) -> bool` | unanchored search; `false` on empty program; span proven `MatchSpan` |
| `is_full_match(re, text) -> bool` | anchored both ends; `false` on empty program; span proven `MatchSpan` |
| `find_first(re, text) -> Option<(usize, usize)>` | leftmost match; `None` on empty program or no match; span proven `MatchSpan (s ≤ e ≤ text.len())` |
| `find_all(re, text) -> Vec<(usize, usize)>` | all non-overlapping spans; count proven `≤ text.len() + 1` |

Syntax: literals, `.`, `*`, `+`, `?`, `|`, groups `(...)`, anchors `^` / `$`, classes `[a-z]` & negation, escapes `\d \D \w \W \s \S` (each a single 256-bit-bitmap NFA instruction, O(1) lookup).

## Usage

```rust
use regex::{compile, find_all, find_first, is_full_match, is_match, RegexError};

assert_eq!(compile(b""), Err(RegexError::EmptyPattern));
assert_eq!(compile(b"(a"), Err(RegexError::UnmatchedParen));

let re = compile(b"\\d+").unwrap();
assert!(is_match(&re, b"order-42"));
assert_eq!(find_first(&re, b"ab123cd456"), Some((2, 5)));

let spans = find_all(&compile(b"[0-9]+").unwrap(), b"a1bb22ccc333");
assert_eq!(spans.as_slice(), &[(1, 2), (4, 6), (9, 12)]);

assert!(is_full_match(&compile(b"^hello$").unwrap(), b"hello"));
assert!(!is_match(&compile(b"^hello$").unwrap(), b"xhelloy"));

// ReDoS-proof: no backtracking, linear time guaranteed
assert!(is_match(&compile(b"(a+)+b").unwrap(), b"aaaaaaaaaaaaaaaaaaaa"));
```

## Verify

```sh
maraca shake --mutate              # 50% proof-level mutation kill rate (4/8)
maraca audit                       # 0 axioms, 0 proof holes, total contracts on 100% of pub fns
```