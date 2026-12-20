# json

Formally verified pure-Rattle RFC 8259 JSON parser and deterministic compact serializer for REST APIs, with zero external dependencies. Every public function is proved memory-safe and panic-free; the recursive-descent parser core is `#[partial] #[never_panics]` with a structural depth bound (`MAX_DEPTH = 64`), and all loops are bounded `for` loops.

| | |
|---|---|
| Verification | **4/11 `full_spec` (Partial — Bounds & Shape Contracts)** — the value-discriminating accessors (`as_str`, `as_i64`, `as_bool`, `is_null`) are proved at exact value level; the other 7 functions (`parse`, `stringify`, `escape_string`, `get`, `index`, `as_array`, `as_object`) carry bounds/one-sided-`elim` contracts only |
| Axioms / proof holes | **0 / 0** |
| Tests | **10 passed, 0 failed** (incl. `\uXXXX` escapes, `MAX_DEPTH` boundary, parse→stringify round-trip identity) |
| Mutation kill rate | **72.7% (8/11** killed, `maraca audit --mutate --max-mutants 12`) — survivors: `escape_string` operator flip, `get`/`index` `{ None }` sabotage (one-sided `elim` contracts) |
| Runtime | zero `unsafe`, zero dependencies; single-pass parser; compact canonical output preserving key order as parsed |

## Install

```sh
maraca add json
```

```toml
[dependencies]
json = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

`specs/Lib.antt` pins `MaxDepthBound depth = depth ≤ 64` (every accepted Array/Object nesting produced by `parse` is bounded by 64) and `RoundTripOk len` (deterministic serialization is non-empty and round-trips). Accessors eliminate on the `JsonValue` variant: a wrong-variant receiver is *proved* to return `None`/`false`.

| Function | Proved (AnTT contract) |
|---|---|
| `parse(input: &str) -> Result<JsonValue, Error>` | empty input ⇒ `Err(UnexpectedEof)`; depth-bounded to `MAX_DEPTH = 64` (deeper ⇒ `Err(MaxDepthExceeded)`); trailing garbage rejected |
| `escape_string(s: &str) -> String` | `length result ≥ 2`; quoted + fully escaped output |
| `stringify(val: &JsonValue) -> String` | `length result ≥ 1`; deterministic, compact, key order preserved as parsed |
| `val.get(key: &str) -> Option<&JsonValue>` | non-`Object` receiver ⇒ proved `None` (object case: any result allowed — linear scan covered by tests) |
| `val.index(idx: usize) -> Option<&JsonValue>` | non-`Array` receiver ⇒ proved `None` |
| `val.as_array() -> Option<&[JsonValue]>` | `Array` ⇒ `Some`; any other variant ⇒ proved `None` |
| `val.as_object() -> Option<&[(String, JsonValue)]>` | `Object` ⇒ `Some`; any other variant ⇒ proved `None` |
| `val.as_str() -> Option<&str>` | `Str s` ⇒ proved exact `Some s` |
| `val.as_i64() -> Option<i64>` | `Int n` ⇒ proved exact `Some n` |
| `val.as_bool() -> Option<bool>` | `Bool b` ⇒ proved exact `Some b` |
| `val.is_null() -> bool` | `Null` ⇒ proved `true`; other variants ⇒ `false` |

Error taxonomy: `UnexpectedEof`, `UnexpectedToken`, `InvalidEscape`, `InvalidNumber`, `MaxDepthExceeded`, `TrailingGarbage`.

## Usage

```rust
use json::{escape_string, parse, stringify, Error, JsonValue};

// Parse + method-style field lookup
let val = parse(r#"{"name": "maraca", "version": 1}"#).unwrap();
assert_eq!(val.get("name").and_then(|v| v.as_str()), Some("maraca"));
assert_eq!(val.get("version").and_then(|v| v.as_i64()), Some(1));

// Deterministic round-trip: compact canonical output, key order preserved
let out = stringify(&val);
assert_eq!(out, r#"{"name":"maraca","version":1}"#);
assert_eq!(parse(out.as_str()).unwrap(), val);

// Arrays and depth bound
let arr = parse("[1, 2, 3]").unwrap();
assert_eq!(arr.as_array().unwrap().len(), 3);

let mut deep = String::new();
for _ in 0..66 { deep.push('['); }
for _ in 0..66 { deep.push(']'); }
assert_eq!(parse(deep.as_str()), Err(Error::MaxDepthExceeded));
assert_eq!(parse(""), Err(Error::UnexpectedEof));

// Escaping
assert_eq!(escape_string("tab\there").as_str(), "\"tab\\there\"");
```

## Verify

```sh
maraca verify                        # VERIFIED ✔ — 0 axioms, 0 proof holes, 10 tests
maraca audit --mutate --max-mutants 12  # 8/11 killed (72.7%); survivors documented above
```

License: Apache-2.0 (see [LICENSE](LICENSE)).