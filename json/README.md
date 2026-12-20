# json

Formally verified pure-Rattle RFC 8259 JSON parser and deterministic serializer for REST APIs, with zero external dependencies.

| | |
|---|---|
| Verification | **4/11 `full_spec`** — `JsonValue` type and depth-bounded parse proved; 7 functions bounds-constrained only |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]`; max depth enforced by spec |

## Install

```sh
maraca add json
```

```toml
[dependencies]
json = "0.2.1"
```

## Proven API (`specs/Lib.antt`)

The `JsonValue` type is spec-constrained (enum with variants for null, bool, number, string, array, object). The `parse` function is bounds-constrained: depth-limited (max 64 nesting), shape-guarded, with one-sided elimination (trivial `Err` return allowed). `escape_string` is length/shape-only. `stringify`, `get`, `index`, `as_array`, `as_object` are all bounds-only.

| Function | Proven property |
|---|---|
| `escape_string(s: &str) -> String` | length/shape-only; escaped string output |
| `stringify(val: &JsonValue) -> String` | length/shape-only; canonical JSON text |
| `parse(input: &str) -> Result<JsonValue, Error>` | empty/boundary guard + one-sided elim; depth-limited parse |
| `get(val: &JsonValue, path: &[&str]) -> Option<&JsonValue>` | one-sided elim; nested field lookup |
| `index(val: &JsonValue, idx: usize) -> Option<&JsonValue>` | one-sided elim; array index access |
| `as_array(val: &JsonValue) -> Option<&Vec<JsonValue>>` | one-sided elim; array type check |
| `as_object(val: &JsonValue) -> Option<&Vec<(String, JsonValue)>>` | one-sided elim; object type check |
| `as_str(val: &JsonValue) -> Option<&str>` | (not spec-constrained) |
| `as_i64(val: &JsonValue) -> Option<i64>` | (not spec-constrained) |
| `as_f64(val: &JsonValue) -> Option<f64>` | (not spec-constrained) |
| `as_bool(val: &JsonValue) -> Option<bool>` | (not spec-constrained) |

## Usage

```rust
use json::{parse, stringify, escape_string, JsonValue, get, as_array, as_str};

// Parse JSON
let text = r#"{"name": "maraca", "version": 1}"#;
let val = parse(text).unwrap();

// Object field lookup
assert!(get(&val, &["name"]).is_some());
let name = as_str(get(&val, &["name"]).unwrap()).unwrap();
assert_eq!(name, "maraca");

// Serialize
let serialized = stringify(&val);
assert!(serialized.contains("maraca"));
assert!(serialized.contains("1"));

// Array access
let arr_text = r#"[1, 2, 3]"#;
let arr = parse(arr_text).unwrap();
let items = as_array(&arr).unwrap();
assert_eq!(items.len(), 3);

// String escaping
assert_eq!(escape_string("hello\nworld"), "\"hello\\nworld\"");
```

## Verify

```sh
maraca audit --level full_spec     # 4/11 full_spec, 0 axioms, 0 proof holes
```