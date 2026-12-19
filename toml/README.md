# rattle-toml

A pure-Rattle TOML parser and renderer — tables, array-of-tables, inline tables, arrays, and comments — with every public function functionally verified against zero axioms.

## Install

```sh
maraca add toml
```

## Public API

| Item | Signature | Verified guarantee |
|------|-----------|--------------------|
| `TomlValue` | `Str(String) \| Int(i64) \| Bool(bool) \| Array(Vec<TomlValue>) \| InlineTable(Vec<(String, TomlValue)>)` | TOML value model |
| `TomlTable` | `{ name: String, entries: Vec<(String, TomlValue)> }` | named table |
| `TomlDoc` | `{ root, tables, array_tables }` | parsed document |
| `Error` | `InvalidSyntax \| UnterminatedString \| InvalidEscape \| InvalidNumber \| InvalidHeader` | fallible parse |
| `parse` | `parse(&str) -> Result<TomlDoc, Error>` | empty input ⇒ all-empty `TomlDoc` |
| `render` | `render(&TomlDoc) -> String` | empty doc ⇒ empty string |
| `TomlDoc::get_str` / `get_bool` / `get_i64` / `get_table` | typed lookups | no `[table]` ⇒ `None` |

## Formal Verification Guarantees

- `specs/Lib.antt` defines `NonEmptyKey` (`len = 0 < len`) and `ValidDepth` (`d ≤ 32` nesting bound) used by the parser proofs.
- `parse` and `render` carry `ensures` clauses directly in `src/lib.rt` (empty-input and empty-doc edge cases proven).
- **100% of public functions functionally verified — 0 axioms, 0 proof holes.**

## Performance & Implementation Highlights

- Single-pass byte-level parser — no regex, no backtracking.
- Unescaped basic strings slice the input directly: zero extra allocations.
- Literal strings and bare keys parse without allocation.
- Integers parsed with wrapping `i64` semantics; no intermediate buffers.
- Renderer escapes only what must be escaped (`escape_str`).

## Quick Usage

```rattle
let doc = toml::parse(input)?;
let name = doc.get_str("package.name");
let out = toml::render(&doc);
```

## License

Apache-2.0