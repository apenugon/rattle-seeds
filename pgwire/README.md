# pgwire

Formally verified PostgreSQL wire protocol v3 codec, typed SQL value model, injection-proof SQL quoting, and SCRAM-SHA-256 authentication primitives for Rattle.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**) |
| Verification | **1/27 `full_spec`** — exact `TxStatus::code`; remaining contracts are bounds/shape guards plus tested wire behavior |
| Axioms / holes | **0 / 0** |
| Runtime | total encoder/decoder surface; verified `base64`, `hmac`, and `sha256` dependencies |

## Install

```sh
maraca add pgwire
```

```toml
[dependencies]
pgwire = "0.1.0"
sha256 = "*"
hmac = "*"
base64 = "*"
```

## Proven API (`specs/Lib.antt`)

The spec pins PostgreSQL OIDs, protocol 3.0 (`196608`), ReadyForQuery status bytes, frame-header validity, quoted identifier/literal length laws, binary-value round-trip shape, and NULL marker semantics.

| Function / type | Proved or tested behavior |
|---|---|
| `TxStatus::code()` | **full_spec** exact byte map: `Idle → 73`, `InProgress → 84`, `Failed → 69` |
| `encode_startup`, `encode_query`, `encode_parse`, `encode_bind`, `encode_execute`, `encode_sync`, `encode_terminate`, `encode_password` | exact/lower-bound output length and total frame shape; tags, NUL terminators, and protocol version covered by tests |
| `decode_backend_frame`, `decode_ready_for_query`, `decode_authentication`, `decode_data_row`, `decode_error_response` | short-buffer guards and `Some`/`None` shape; valid frame decoding covered by tests |
| `encode_pgvalue_binary`, `decode_pgvalue_binary` | exact encoded lengths for scalar variants; round-trip and truncation tests |
| `validate_schema`, `validate_row` | boundary schema guards plus tested duplicate-column and NOT NULL checks |
| `quote_ident`, `quote_literal` | quoted output length `≥ 2`; quote doubling and NUL rejection covered by tests |
| `scram_client_first`, `scram_salted_password`, `scram_client_proof`, `scram_verify_signature` | exact SCRAM client-first length, 32-byte key/proof shape, length-mismatch rejection |

## Usage

```rust
use pgwire::{decode_ready_for_query, encode_query, encode_startup, quote_literal, TxStatus};

let startup = encode_startup("alice", "mydb");
let query = encode_query("SELECT id FROM users");
assert_eq!(decode_ready_for_query(&[b'Z', 0, 0, 0, 5, b'I']), Some(TxStatus::Idle));
assert_eq!(quote_literal("'; DROP TABLE t; --").unwrap(), "'''; DROP TABLE t; --'");
```

## Verify

```sh
maraca audit
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
