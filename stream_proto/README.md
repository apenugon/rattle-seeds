# stream_proto

Formally verified (**11/11 `full_spec ★`**) streaming wire protocol codecs for WebSocket (RFC 6455), Server-Sent Events (WHATWG SSE), gRPC 5-byte length-prefixed framing, and NDJSON — every public encoder and decoder mathematically proved equal to its exact wire-format specification.

| | |
|---|---|
| Version | `0.2.0` (`maraca.toml`) |
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **100% `full_spec` (11/11)** — every public function proved exact against `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **100.0%** (10/10, `maraca audit --mutate`) |
| Tests | **6/6 passing** (including RFC 6455 masked roundtrip, multi-line SSE roundtrip, gRPC & NDJSON) |
| Runtime | zero `unsafe`, zero dependencies, every function `#[total]` |

> **Real bug caught by `full_spec` verification:** Upgrading `decode_sse_event` from bounds-only to exact spec compliance caught a live bug in `v0.1.0` where the field matcher checked `"dataa"` (5 bytes) instead of `"data"` (4 bytes), silently dropping all SSE `data:` payloads! Fixed and proved exact in `v0.2.0`.

## Install

```sh
maraca add stream_proto
```

```toml
[dependencies]
stream_proto = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Exact mathematical specification (`full_spec ★`) |
|---|---|
| `is_control_opcode(op) -> bool` | `result ≡ is_control op_byte` (`Close`/`Ping`/`Pong`) |
| `opcode_from_u8(b) -> Option<WsOpcode>` | exact bijection on `{0x0, 0x1, 0x2, 0x8, 0x9, 0xA}` |
| `apply_mask(payload, mask_key) -> Vec<u8>` | `result ≡ ws_mask_spec payload mask_key` (cyclic 4-byte RFC 6455 XOR mask) |
| `encode_ws_frame(fin, opcode, mask_key, payload) -> Vec<u8>` | `result ≡ encode_ws_frame_spec fin op_byte mk payload` (7/16/64-bit length + masking) |
| `decode_ws_frame(buf, max_payload) -> Option<(...)>` | `result ≡ decode_ws_frame_spec buf max_payload` + `consumed ≤ buf.len()` |
| `encode_sse_event(event, id, retry_ms, data) -> Result<String, Error>` | `Ok s` iff `encode_sse_event_spec ≡ Some s`; `Err(CrLfInjection)` iff CR/LF in `event`/`id` |
| `decode_sse_event(buf) -> DecodeResult` | `Complete` / `Incomplete` matching `decode_sse_event_spec buf` (fields: `event`, `id`, `retry`, `data`) |
| `encode_grpc_frame(compressed, payload) -> Vec<u8>` | `result ≡ encode_grpc_frame_spec compressed payload` (`5 + payload.len()` bytes) |
| `decode_grpc_frame(buf, max_frame_len) -> Option<(...)>` | `result ≡ decode_grpc_frame_spec buf max_frame_len` + `consumed ≤ buf.len()` |
| `encode_ndjson_line(payload) -> Result<Vec<u8>, Error>` | `Ok out` iff `encode_ndjson_line_spec ≡ Some out`; `Err(EmbeddedNewline)` iff `\n` in payload |
| `decode_ndjson_line(buf, max_line_len) -> Option<(Vec<u8>, usize)>` | `result ≡ decode_ndjson_line_spec buf max_line_len` + `consumed ≤ buf.len()` |

## Usage

```rust
use stream_proto::{
    decode_grpc_frame, decode_sse_event, decode_ws_frame,
    encode_grpc_frame, encode_sse_event, encode_ws_frame,
    DecodeResult, WsOpcode,
};

let key = [0x37, 0xFA, 0x21, 0x3D];
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), b"Hello");
assert!(decode_ws_frame(&frame, 1024).is_some());

let sse = encode_sse_event("msg", "42", Some(3000), "hello\nworld").unwrap();
match decode_sse_event(sse.as_bytes()) {
    DecodeResult::Complete { event, .. } => assert_eq!(event.data, "hello\nworld"),
    _ => panic!("expected complete SSE event"),
}

let grpc = encode_grpc_frame(false, b"Hello gRPC");
assert!(decode_grpc_frame(&grpc, 1024).is_some());
```

## Verify

```sh
maraca audit --mutate   # 10/10 mutants killed (100.0%) ✔
maraca audit            # PASSED ✓ (full_spec policy), 11/11 full_spec
maraca verify           # 6/6 tests, 0 axioms, 0 proof holes
maraca bench            # run microbenchmarks
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
