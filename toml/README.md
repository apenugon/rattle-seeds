# toml

Pure-Rattle TOML parser and renderer — comments, root key/value pairs, `[section]` tables, `[[array-of-tables]]`, basic and literal strings, integers, booleans, arrays, and inline tables — the exact subset used by `Seed.toml`, `Seed.lock`, and `~/.maraca/config.toml`. Single-pass byte-level parser: no regex, no backtracking, zero dependencies.

| | |
|---|---|
| Verification | **0/6 `full_spec`** (honest: all public contracts are empty-input laws only, not value-level spec equality); functional correctness is covered by 6 test vectors incl. parse→render→parse round-trip |
| Axioms / proof holes | **0 / 0** |
| Mutation kill rate | **0.0% (0/5** killed, `maraca audit --mutate --max-mutants 12`) — every mutant survived: boundary-only contracts pin nothing on general inputs |
| Runtime | zero `unsafe`, zero panics, zero dependencies; unescaped basic strings slice the input directly (zero extra allocations) |

## Install

```sh
maraca add toml
```

```toml
[dependencies]
toml = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

`specs/Lib.antt` states `NonEmptyKey len = 0 < len` (bare-key length invariant) and `ValidDepth d = d ≤ 32` (bounded array / inline-table nesting). Public contracts are proved boundary laws; the value-level behavior of every feature is pinned by tests instead of spec equality.

| Function | Proved (AnTT contract) | Test-covered only |
|---|---|---|
| `parse(input: &str) -> Result<TomlDoc, Error>` | empty input ⇒ `Ok` all-empty `TomlDoc` (never `Err`) | tables, `[[array-of-tables]]`, inline tables, arrays, literal strings, comments; `UnterminatedString` / `InvalidEscape` / `InvalidNumber` / `InvalidSyntax` / `InvalidHeader` errors |
| `render(doc: &TomlDoc) -> String` | all-empty doc ⇒ empty string | `key = value`, `[table]`, `[[array]]` layout; parse→render→parse round-trip identity |
| `doc.get_str(section, key) -> Option<&str>` | no `[table]` ⇒ `None` | typed lookup from named tables |
| `doc.get_bool(section, key) -> Option<bool>` | no `[table]` ⇒ `None` | typed lookup from named tables |
| `doc.get_i64(section, key) -> Option<i64>` | no `[table]` ⇒ `None` | typed lookup from named tables |
| `doc.get_table(section) -> Option<&[(String, TomlValue)]>` | no `[table]` ⇒ `None` | inline-table entry access |

## Usage

```rust
use toml::{parse, render, Error, TomlValue};

let doc = parse("[seed]\nname = \"demo\"\nversion = \"0.1.0\"\n").unwrap();
assert_eq!(doc.get_str("seed", "name"), Some("demo"));

let rendered = render(&doc);
assert_eq!(parse(rendered.as_str()).unwrap(), doc);  // round-trip identity

let lock = parse("[[seed]]\nname = \"a\"\n\n[[seed]]\nname = \"b\"\n").unwrap();
assert_eq!(lock.array_tables.len(), 2);

assert_eq!(parse("\"unterminated"), Err(Error::UnterminatedString));
assert_eq!(parse("[bad header"), Err(Error::InvalidHeader));

let cfg = parse("items = [1, 2, 3]\nraw = 'C:\\path'\nflag = true\n").unwrap();
match cfg.root.get(1) {
    Some((_, TomlValue::Str(s))) => assert_eq!(s, "C:\\path"),
    _ => unreachable!(),
}
```

## Verify

```sh
maraca verify              # VERIFIED ✔ — 0 axioms, 0 proof holes, 6 tests
maraca audit               # 0/6 full_spec
maraca audit --mutate --max-mutants 12   # 0/5 killed (0.0%) — boundary-only contracts
```

License: Apache-2.0 (see [LICENSE](LICENSE)).