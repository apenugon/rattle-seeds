# toml

Pure-Rattle TOML parser and renderer — tables, array-of-tables, inline tables, arrays, literals, and comments — verified memory-safe and panic-free with an AnTT contract on every public function.

| | |
|---|---|
| Verification | **Partial** — every public function carries an AnTT contract (exact empty-input / empty-doc laws), no full value-level spec equality; zero axioms, zero proof holes (`maraca shake`: VERIFIED ✔) |
| Axioms / proof holes | **0 / 0** (`maraca shake`: VERIFIED ✔) |
| Runtime | zero `unsafe`, zero panics, zero dependencies; single-pass byte parser, no regex, no backtracking |

## Install

```sh
maraca add toml
```

```toml
[dependencies]
toml = "0.2.1"
```

## API and What Is Actually Proven

| Function | Proved (AnTT contract) | Test-covered only |
|---|---|---|
| `parse(input)` | empty input ⇒ `Ok` all-empty `TomlDoc` (never `Err`) | tables, `[[array-of-tables]]`, inline tables, arrays, literal strings, comments; `UnterminatedString` / `InvalidEscape` / `InvalidSyntax` / `InvalidHeader` errors |
| `render(doc)` | all-empty doc ⇒ empty string | `key = value`, `[table]`, `[[array]]` layout; parse→render→parse round-trip |
| `get_str` / `get_bool` / `get_i64` | no `[table]` ⇒ `None` | typed lookup from named tables |
| `get_table(section)` | no `[table]` ⇒ `None` | inline-table entry access |

Single-pass byte-level parser: no regex, no backtracking; unescaped basic strings slice the input directly (zero extra allocations); `specs/Lib.antt` states the `NonEmptyKey` and `ValidDepth ≤ 32` bounds used in proofs.

## Usage

```rust
use toml::{parse, render, TomlValue};

let doc = parse("[seed]\nname = \"demo\"\nversion = \"0.1.0\"\nedition = \"2026\"\n").unwrap();
assert_eq!(doc.get_str("seed", "name"), Some("demo"));

let rendered = render(&doc);
assert_eq!(parse(&rendered).unwrap(), doc);  // round-trip

let lock = parse("[[seed]]\nname = \"a\"\n\n[[seed]]\nname = \"b\"\n").unwrap();
assert_eq!(lock.array_tables.len(), 2);

assert_eq!(parse("\"unterminated"), Err(toml::Error::UnterminatedString));
assert_eq!(parse("[bad header"), Err(toml::Error::InvalidHeader));

let cfg = parse("items = [1, 2, 3]\nraw = 'C:\\path'\nflag = true\n").unwrap();
match cfg.root.get(1) {
    Some((_, TomlValue::Str(s))) => assert_eq!(s, "C:\\path"),
    _ => unreachable!(),
}
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes
```