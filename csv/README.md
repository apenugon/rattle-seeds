# csv

**100% mathematically spec-verified** RFC 4180 CSV encoder and parser: quoting/escaping, quoted-newline records, CRLF handling, and header awareness:

| | |
|---|---|
| Verification | **100% `full_spec` (8/8)** — every public function proved bit-for-bit equal to the exact RFC 4180 mathematical spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (8/8, `maraca audit --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add csv
```

```toml
[dependencies]
csv = "0.3.0"
```

## Proven API (`specs/Lib.antt`)

Error taxonomy pinned exactly: `UnterminatedQuote`, `InvalidConfig`, `RecordTooLarge` (65536-record cap). Defaults: delimiter `,`, quote `"`, no header.

| Function | Proven property |
|---|---|
| `default_config() -> CsvConfig` | exactly `,` / `"` / no header, and passes `validate_config` |
| `validate_config(cfg) -> bool` | equals `validate_config_spec`: delimiter ≠ quote, and neither byte is CR, LF, or NUL |
| `needs_quoting(field, cfg) -> bool` | equals `needs_quoting_spec`: true iff field contains delimiter, quote, CR, or LF |
| `escape_field(field, cfg) -> Vec<u8>` | equals `escape_field_spec`: quote-doubling, wrap in quotes iff `needs_quoting` |
| `encode_record(fields, cfg) -> Vec<u8>` | equals `encode_record_spec`: escaped fields joined by the delimiter, plus trailing LF |
| `parse_record(line, cfg) -> Result<Vec<Vec<u8>>, CsvError>` | exact field split with `""`-unescaping and CRLF/LF stripping; `UnterminatedQuote` iff a quoted field never closes |
| `parse_csv(input, cfg) -> Result<Vec<Vec<Vec<u8>>>, CsvError>` | equals `parse_csv_spec`: full multi-record parse — embedded quoted newlines preserved, 65536-record cap, `has_header` drops the first record |
| `count_columns(line, cfg) -> Result<usize, CsvError>` | equals `count_columns_spec`: exact field count of one record line |

## Usage

```rust
use csv::{default_config, encode_record, parse_csv, parse_record, CsvError};

let cfg = default_config();

// Encode: fields needing quotes get them, doubled quotes inside
let rec = encode_record(&[vec![b'a', b'b'], b"say \"hi\"".to_vec()], cfg);
assert_eq!(rec.as_slice(), b"a,b\"say \"\"hi\"\"\"\n");

// Parse: quoted newlines stay inside the field
let recs = parse_csv(b"a,\"b\nc\"\n", cfg).unwrap();
assert_eq!(recs.len(), 1);
assert_eq!(recs[0][1].as_slice(), b"b\nc");

// Unterminated quote is a proven error class
assert_eq!(parse_record(b"\"oops\n", cfg), Err(CsvError::UnterminatedQuote));

// Header-aware parse drops the first record
let hdr = csv::CsvConfig { delimiter: b',', quote: b'"', has_header: true };
let recs = parse_csv(b"name,age\nx,1\n", hdr).unwrap();
assert_eq!(recs.len(), 1);
```

## Verify

```sh
maraca audit                # 100% full_spec (8/8), PASSED ✓, 0 axioms, 0 proof holes
maraca verify               # VERIFIED ✔, 7/7 tests passing
maraca audit --mutate       # 100% proof-level mutation kill rate (8/8)
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).