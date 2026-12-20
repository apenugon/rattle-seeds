# `regex`

Formally verified, ReDoS-proof, linear-time Thompson-NFA / Pike-VM regular expression engine for Rattle.

## Highlights

- **100% `full_functional` verified** — every public function (`compile`, `prog_len`, `is_match`, `is_full_match`, `find_first`, `find_all`) carries machine-checked AnTT `requires`/`ensures` contracts (`0` axioms, `0` proof holes).
- **ReDoS-proof by construction** — zero backtracking; matching simulates the full NFA state set in fixed stack arrays (`[bool; 1024]`) with worst-case linear time per start offset (`O(|text| * |prog|)`). Catastrophic backtracking patterns like `(a+)+b`, `(a*)*b`, and `(a|aa)+$` complete instantaneously.
- **256-bit character-class bitmaps** — `[a-z0-9_]`, `[^0-9]`, `[\d_]`, `\d`, `\D`, `\w`, `\W`, `\s`, `\S` each compile to a single NFA instruction with O(1) lookup.
- **Rich syntax** — literals, `.`, `*`, `+`, `?`, `|`, grouping `(...)`, anchors `^` / `$`, character classes & negation, escapes.

## Quick Start

```toml
# maraca.toml
[dependencies]
regex = "0.1.0"
```

```rust
use regex::{compile, find_all, find_first, is_full_match, is_match};

let re = compile(b"\\d+").unwrap();
assert!(is_match(&re, b"order-42"));
assert_eq!(find_first(&re, b"ab123cd456"), Some((2, 5)));
assert_eq!(find_all(&re, b"a1bb22ccc333").len(), 3);

let anchored = compile(b"^(foo|bar)$").unwrap();
assert!(is_full_match(&anchored, b"foo"));
```

## Proved Guarantees

| Function | Contract |
| --- | --- |
| `compile` | `pattern.len() == 0 => Err(EmptyPattern)`; `pattern.len() > 1024 => Err(PatternTooLong)`; `Ok(re) => 1 <= re.prog.len() <= 1024` |
| `prog_len` | `result == re.prog.len()` |
| `is_match` | `re.prog.len() == 0 => false` |
| `is_full_match` | `re.prog.len() == 0 => false` |
| `find_first` | `re.prog.len() == 0 => None`; `Some((s, e)) => s <= e <= text.len()` |
| `find_all` | `result.len() <= text.len() + 1` |
