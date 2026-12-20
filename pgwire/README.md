# pgwire

Formally verified PostgreSQL wire protocol v3 codec with typed SQL data,
SQL-injection-proof quoting, and SCRAM-SHA-256 authentication — every public
function `#[total]` (memory-safe, panic-free) and machine-checked in AnTT.

```toml
# maraca.toml
[dependencies]
pgwire = "0.1.0"
```

Part of [rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead,
`#[total]` Rattle seeds with every public function machine-checked in AnTT
(`0` axioms, `0` proof holes).

## Public API

### Types

| Item | Description |
| --- | --- |
| `PgOid` + constants | PostgreSQL type OIDs: `BOOL`, `BYTEA`, `INT2/4/8`, `TEXT`, `FLOAT4/8`, `VARCHAR`, `UUID`, `JSONB` |
| `PgValue` | typed SQL value: `Bool`, `ByteA`, `Int2/4/8`, `Text`, `Float4/8`, `Varchar`, `Uuid`, `Jsonb`, `Null` |
| `TxStatus` | ReadyForQuery transaction status (`Idle`/`InProgress`/`Failed`) with `code`/`from_code` |
| `AuthType` | authentication request kinds: `Ok`, `CleartextPassword`, `Md5Password`, `Sasl` |
| `ColumnDef` / `TableSchema` | column definitions and table schemas with NOT NULL flags |

### Frontend message encoders (all `#[total]`)

| Item | Description |
| --- | --- |
| `encode_startup(user, database) -> Vec<u8>` | StartupMessage, protocol 3.0 (`196608`) |
| `encode_query(query) -> Vec<u8>` | Simple Query `'Q'` |
| `encode_parse(name, query, param_oids) -> Vec<u8>` | Parse `'P'` |
| `encode_bind(portal, stmt, param_values) -> Vec<u8>` | Bind `'B'` with binary-encoded parameters |
| `encode_execute(portal, max_rows) -> Vec<u8>` | Execute `'E'` |
| `encode_sync() -> Vec<u8>` | Sync `'S'` (exact 5-byte frame) |
| `encode_terminate() -> Vec<u8>` | Terminate `'X'` (exact 5-byte frame) |
| `encode_password(password) -> Vec<u8>` | PasswordMessage `'p'` |

### Backend frame decoders (all `#[total]`)

| Item | Description |
| --- | --- |
| `decode_backend_frame(buf) -> Option<(u8, i32)>` | frame header: tag + length (≥ 4) |
| `decode_ready_for_query(buf) -> Option<TxStatus>` | ReadyForQuery `'Z'` status byte |
| `decode_authentication(buf) -> Option<AuthType>` | Authentication `'R'` request codes 0/3/5/10 |
| `decode_data_row(buf, start) -> Option<(u16, Vec<Option<Vec<u8>>>)>` | DataRow `'D'` with SQL NULL (`-1`) columns |
| `decode_error_response(buf) -> Option<Vec<u8>>` | ErrorResponse `'E'` — extracts the `'M'` message field |

### Typed value codec, schema, quoting, SCRAM (all `#[total]`)

| Item | Description |
| --- | --- |
| `encode_pgvalue_binary` / `decode_pgvalue_binary` | binary wire codec for core `PgValue` variants |
| `validate_schema` / `validate_row` | duplicate-column and NOT NULL / column-count validation |
| `quote_ident` / `quote_literal` | injection-proof quoting: doubles `"`/`'`, rejects NUL |
| `scram_client_first` | RFC 5802 client-first message `n,,n=<user>,r=<nonce>` |
| `scram_salted_password` | SCRAM `Hi(password, salt, iterations)` over verified `hmac::hmac_sha256` |
| `scram_client_proof` / `scram_verify_signature` | proof computation + constant-time 32-byte comparison |
| `base64_encode` / `base64_decode` | delegates to the verified `base64` seed |

## What Is Formally Proved vs. Tested

`maraca shake` status: **VERIFIED ✔** — `proved: true`, `0` axioms,
`0` unproved modules, `0` proof holes, bazel build/test ok, 7/7 tests passed.

**Spec compliance: 1/27 `full_spec` — Partial (Bounds & Shape Contracts).**
Only `TxStatus::code` has an exact functional contract (each variant maps to a
precise wire byte). The other 26 contracts are proved length/shape/bounds
properties. Do not advertise "full protocol correctness" — that is not proved.

| Property | Formally proved (AnTT contract) | Test-covered only |
| --- | --- | --- |
| Totality | ✔ All fns `#[total]`: memory-safe, panic-free, zero unchecked casts | — |
| `TxStatus::code` | ✔ **full_spec**: exact byte mapping — Idle→73, InProgress→84, Failed→69 | — |
| `TxStatus::from_code` | conditional guards: 73/84/69 map to the right variant (unconstrained otherwise) | invalid bytes ⇒ `None` |
| `encode_startup` | exact output length `10 + len(user) + len(database)` | protocol version `196608`; NUL terminators; byte layout |
| `encode_query` / `encode_parse` / `encode_bind` / `encode_execute` / `encode_sync` / `encode_terminate` / `encode_password` | exact or lower-bound output length (`sync`/`terminate` exactly 5 bytes) | tags `'Q'`/`'P'`/`'B'`/`'E'`/`'S'`/`'X'`/`'p'`; length field self-consistency; NUL termination |
| `decode_backend_frame` | `None` when buffer < 5 bytes; `Some ⇒ length ≥ 4` | short/invalid frames rejected |
| `decode_ready_for_query` | `None` when buffer < 6 bytes | `'Z'` frame ⇒ `Idle`; wrong tag rejected |
| `decode_authentication` | `None` when buffer < 9 bytes | SASL code 10 decoded; unknown code rejected |
| `decode_data_row` | `None` when < 7 bytes; `Some ⇒ cols.len() == col_count` | NULL column (`-1`) handling; error-message extraction from `'E'` |
| `encode_pgvalue_binary` | exact encoded lengths: Bool→1, Int2→2, Int4→4, Int8→8, Null→0 | Int4/Int8/Bool/Text round-trips; short input ⇒ `None` |
| `decode_pgvalue_binary` | `None` on short input for OIDs 16/20/21/23 | Text decode; truncated buffer rejected |
| `validate_schema` / `validate_row` | `≤1` column ⇒ valid; row length mismatch ⇒ `false` | duplicate names rejected; NOT NULL enforcement |
| `quote_ident` / `quote_literal` | `Ok ⇒ result length ≥ 2` | quote doubling; NUL rejected; `'; DROP TABLE` neutralized |
| `scram_client_first` | exact length `8 + len(username) + len(nonce)` | exact `n,,n=...,r=...` message |
| `scram_salted_password` / `scram_client_proof` | result always 32 bytes | deterministic salted password; signature verification |
| `scram_verify_signature` | mismatched lengths ⇒ `false` | constant-time 32-byte comparison |
| `base64_encode` / `base64_decode` | empty input boundaries | round-trip over verified `base64` seed |

## Usage

```rust
// Connect: startup, then a simple query.
let startup = encode_startup("alice", "mydb");
let query   = encode_query("SELECT id, name FROM users");

// Decoding a backend ReadyForQuery('Z') frame.
let frame = [b'Z', 0, 0, 0, 5, b'I'];
assert_eq!(decode_ready_for_query(&frame), Some(TxStatus::Idle));

// Injection-proof literal quoting.
let lit = quote_literal("'; DROP TABLE t; --").unwrap(); // "'''; DROP TABLE t; --'"

// SCRAM-SHA-256 primitives.
let first  = scram_client_first("alice", "rOprNGfwEbeRWgbNEkqO");
let salted = scram_salted_password("pencil", b"salt", 4096);
assert_eq!(salted.len(), 32);
```

## Verification

```console
$ maraca shake --brief
...
  Status:          VERIFIED ✔
  proved           : true
  axioms           : 0
  proof holes      : 0
  tests passed     : 7
  spec compliance  : 1/27 full_spec — Partial (Bounds & Shape Contracts)
```

## License

Apache-2.0. See [LICENSE](../LICENSE).