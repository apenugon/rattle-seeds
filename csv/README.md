# `csv`

Formally verified, single-pass RFC 4180 CSV parser, field escaper, record serializer, and column counter for Rattle.

## Highlights

- **8/8 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`8/8` proof-mutation kill rate (100.0%)** via `maraca shake --mutate`).
- **Complete RFC 4180 mathematical specs in `specs/Lib.antt`:**
  - `default_config`: exact `,` / `"` / `has_header = false`
  - `validate_config`: `result ≡ validate_config_spec cfg.delimiter cfg.quote`
  - `needs_quoting`: `result ≡ needs_quoting_spec field.now cfg.delimiter cfg.quote`
  - `escape_field`: `result ≡ escape_field_spec field.now cfg.delimiter cfg.quote`
  - `encode_record`: `result ≡ encode_record_spec fields.now cfg.delimiter cfg.quote`
  - `parse_record`: exact CRLF/LF stripping, `""` quote escaping, `InvalidConfig` / `UnterminatedQuote` / `Ok fs`
  - `parse_csv`: exact multi-record scanner preserving quoted newlines, 65,536-record DoS cap, and `has_header` row dropping
  - `count_columns`: exact column count via `parse_record_spec`

## Quick Start

```toml
# maraca.toml
[dependencies]
csv = "0.2.0"
```

```rust
use csv::{default_config, encode_record, parse_csv};

let cfg = default_config();
let rows = parse_csv(b"a,\"b,c\"\n1,\"hello \"\"world\"\"\"\n", cfg).unwrap();
assert_eq!(rows.len(), 2);
```
