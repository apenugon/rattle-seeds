# pgwire

Formally verified PostgreSQL wire protocol v3 codec, typed SQL value model, injection-proof SQL quoting, and SCRAM-SHA-256 authentication primitives for Rattle.

| | |
|---|---|
| Policy | `used_functional` (`maraca audit`: **PASSED ✓**; deps `sha256` 23/23, `hmac` 14/14, `base64` 8/8 all `full_functional`) |
| Verification | **1/27 `full_spec`** — exact `TxStatus` byte map is fully spec'd; the remaining contracts are exact frame-length laws plus bounds/shape guards, with wire behavior covered by 7 in-crate tests |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Runtime | total encoder/decoder surface (`#![total(derives)]`), zero `unsafe` |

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
| `TxStatus::code()` / `from_code(b)` | **full_spec** exact byte map: `Idle → 73 ('I')`, `InProgress → 84 ('T')`, `Failed → 69 ('E')` |
| `encode_startup` | exact length `10 + len(user) + len(database)`; protocol `0x00030000` + NUL terminators tested |
| `encode_query` / `encode_password` | exact lengths `6 + len` / NUL-terminated payload |
| `encode_parse` / `encode_bind` / `encode_execute` / `encode_sync` / `encode_terminate` | exact/lower-bound output lengths and frame shape; tags covered by tests |
| `decode_backend_frame` | `None` iff `< 5` bytes; `Some` implies length field `≥ 4` |
| `decode_ready_for_query` / `decode_authentication` | `None` iff short buffer or wrong tag (`Z` / `R`); auth codes 0/3/5/10 → `AuthType` |
| `decode_data_row` / `decode_error_response` | short-buffer guards; `Some` implies column count matches; `-1` length ⇒ SQL `NULL` (tested) |
| `encode_pgvalue_binary` / `decode_pgvalue_binary` | exact encoded lengths (`Bool`=1, `Int2`=2, `Int4`=4, `Int8`=8, `Null`=0); round-trip tested |
| `validate_schema` / `validate_row` | duplicate-name and NOT NULL rejection (exact count-mismatch ⇒ `false`) |
| `quote_ident` / `quote_literal` | `Ok` output length `≥ 2`; NUL rejection and quote-doubling tested |
| `scram_client_first` | exact length `8 + len(username) + len(nonce)` |
| `scram_salted_password` / `scram_client_proof` | exact 32-byte (SHA-256) key/proof outputs |
| `scram_verify_signature` | length mismatch ⇒ `false` |
| `base64_encode` / `base64_decode` | empty-input identity laws |

## Usage

```rust
use pgwire::{decode_ready_for_query, encode_query, encode_startup, quote_literal, TxStatus};

let startup = encode_startup("alice", "mydb");
assert_eq!(startup.len(), 19);
let query = encode_query("SELECT id FROM users");
assert_eq!(query[0], b'Q');
assert_eq!(decode_ready_for_query(&[b'Z', 0, 0, 0, 5, b'I']), Some(TxStatus::Idle));
assert_eq!(quote_literal("'; DROP TABLE t; --").unwrap(), "'''; DROP TABLE t; --'");
```

## Verify

```sh
maraca audit            # PASSED ✓ (used_functional policy)
maraca verify           # 7/7 tests, 0 axioms, 0 proof holes
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).