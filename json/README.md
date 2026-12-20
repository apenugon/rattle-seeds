# json

Pure-Rattle RFC 8259 JSON parser and deterministic serializer, verified memory-safe and panic-free with every public function carrying a machine-checked AnTT contract.

| | |
|---|---|
| Verification | **Partial (`used_functional`-style)** — every public function carries an AnTT contract (bounds, guards, exact edge-case laws), but no full value-level spec equality; parser is `#[partial] #[never_panics]` with structural depth bound |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`, zero panics, zero dependencies; flat helpers `#[total]`, parser core `#[partial] #[never_panics]` |

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds). Specs: `specs/Lib.antt` (`MaxDepthBound depth = depth ≤ 64`).

## Install

```sh
maraca add json
```

```toml
[dependencies]
json = "0.2.1"
```

## API and What Is Actually Proven

| Function | Proved (AnTT contract) | Test-covered only |
|---|---|---|
| `escape_string(s)` | result length `≥ 2` (always quoted) | exact `\" \\ \/ \b \f \n \r \t` and `\uXXXX` escaping |
| `stringify(val)` | result length `≥ 1` | deterministic compact output, stable key order, ASCII-only, round-trip with `parse` |
| `parse(input)` | empty input ⇒ `Err(UnexpectedEof)`; `Ok` ⇒ input non-empty | strict RFC 8259 grammar, `i64` integer range, all escapes, depth bound 64 (`MaxDepthExceeded`) |
| `get` / `index` / `as_array` / `as_object` / `as_str` / `as_i64` / `as_bool` / `is_null` | type-guarded `Some` only on matching variant, `None` otherwise | lookup semantics exercised by tests |

`specs/Lib.antt` states `MaxDepthBound depth = depth ≤ 64`; all helpers `#[total]`, recursive parser core `#[partial] #[never_panics]` with bounded loops.

## Usage

```rust
use json::{parse, stringify, JsonValue};

let doc = r#"{"status":"ok","version":"0.1.0","uptime_secs":3600,"ready":true}"#;
let v = parse(doc).unwrap();
assert_eq!(v.get("status").and_then(|s| s.as_str()), Some("ok"));
assert_eq!(v.get("uptime_secs").and_then(|n| n.as_i64()), Some(3600));
assert_eq!(stringify(&v), doc);  // deterministic round-trip

assert_eq!(parse("01"), Err(json::Error::InvalidNumber));
assert_eq!(parse("\"unterminated"), Err(json::Error::UnexpectedEof));
assert_eq!(parse("[]]"), Err(json::Error::TrailingGarbage));
assert_eq!(parse("1.5"), Err(json::Error::InvalidNumber));  // integers only
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes
```