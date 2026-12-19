# json

A formally verified, zero-dependency [Rattle](https://github.com/apenugon/rattle) 0.1.0 library seed implementing RFC 8259 JSON parsing and deterministic serialization, tailored for REST APIs like `maraca-registry`.

## Features

- `parse(input: &str) -> Result<JsonValue, Error>` — strict RFC 8259 parser:
  whitespace skipping, `null`, `true`/`false`, signed 64-bit integers,
  strings with `\" \\ \/ \b \f \n \r \t` and ASCII `\uXXXX` escapes,
  nested arrays/objects bounded by `MAX_DEPTH = 64`.
- `stringify(val: &JsonValue) -> String` — deterministic compact serializer
  (stable key order, pure-ASCII output) that round-trips with `parse`.
- `escape_string(s: &str) -> String` — RFC 8259 string escaping.
- Convenience accessors: `get`, `index`, `as_array`, `as_object`, `as_str`,
  `as_i64`, `as_bool`, `is_null`.

## Verification

All functions are memory-safe and panic-free. Flat helpers are `#[total]`;
the recursive parser is `#[partial] #[never_panics]` with a structural depth
bound. Every loop is a bounded `for` loop, so AnTT generates termination
measures automatically with zero proof holes.

```bash
maraca shake --brief   # → Status: VERIFIED ✔  axioms: 0  proof holes: 0
```

## Layout

- `src/lib.rt` — implementation + unit tests
- `specs/Lib.antt` — formal specifications
- `proofs/Lib.antt` — proof tactics

## License

Apache-2.0
