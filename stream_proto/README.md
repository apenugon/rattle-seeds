# stream_proto

Formally verified streaming wire protocol codecs for WebSocket (RFC 6455), SSE (WHATWG event-stream), gRPC-style length-prefixed framing, and NDJSON — all `#[total]`, zero dependencies, 30/30 tests green.

| | |
|---|---|
| Verification | **Partial (Bounds & Shape Contracts)** — `2/11 full_spec`: `is_control_opcode` and `opcode_from_u8` have exact value-level contracts; the other 9 have consumed-byte bounds / output-shape only. Round-trip and header-rule strictness are regression-tested, not yet proved |
| Axioms / proof holes | **0 / 0** (`maraca shake`: VERIFIED ✔, 30/30 tests) |
| Policy | `used_functional` with `require_proved = true` |
| Runtime | zero `unsafe`, zero panics, zero dependencies |

## Install

```sh
maraca add stream_proto
```

```toml
[dependencies]
stream_proto = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Public types: `WsOpcode` (Continuation / Text / Binary / Close / Ping / Pong), `SseEvent { event_type, id, data, retry_ms }`, `DecodeResult` (`Complete{event, consumed}` / `Incomplete` / `Invalid`), `Error` (`InvalidOpcode`, `ReservedBits`, `PayloadTooLarge`, `CrLfInjection`, `InvalidCompressedFlag`, `EmbeddedNewline`, `InvalidFrame`).

| Function | Formally proved | Regression-tested only |
|---|---|---|
| `is_control_opcode(op) -> bool` | **full_spec**: exact per-variant truth table (0,1,2 ⇒ `false`; 8,9,10 ⇒ `true`) | — |
| `opcode_from_u8(b) -> Option<WsOpcode>` | **full_spec**: `Some` iff `b ∈ {0,1,2,8,9,10}`, `None` otherwise | — |
| `apply_mask(payload, key) -> Vec<u8>` | length ≡ `payload.len()` (proved involution) | mask-twice round-trip, empty payload |
| `encode_ws_frame(fin, op, mask, payload)` | output length ≥ 2 | FIN + opcode byte, mask bit, 7/16/64-bit length forms |
| `decode_ws_frame(buf, max_payload)` | `consumed ≤ buf.len()` on `Some` | RSV bits, control-FIN rule, ≤125B control payloads, size cap, round-trip |
| `encode_sse_event(event, id, retry, data)` | `Ok` ⇒ output length ≥ 2 | field layout, multi-line `data:`, CRLF-injection rejection, blank-line terminator |
| `decode_sse_event(buf)` | `Complete` ⇒ `consumed ≤ buf.len()` | complete vs incomplete buffers |
| `encode_grpc_frame(compressed, payload)` | exact length `5 + payload.len()` (`requires payload < 4 GiB`) | flag byte, big-endian length prefix |
| `decode_grpc_frame(buf, max_frame_len)` | `consumed ≤ buf.len()` on `Some` | flag > 1 rejected, oversized frame rejected, round-trip |
| `encode_ndjson_line(payload)` | `Ok` ⇒ length ≡ `payload.len() + 1` | embedded-newline rejection |
| `decode_ndjson_line(buf, max_line_len)` | `consumed ≤ buf.len()` on `Some` | line-length cap, incomplete ⇒ `None` |

## Usage

```rust
use stream_proto::{encode_ws_frame, decode_ws_frame, encode_sse_event, decode_sse_event,
                   encode_grpc_frame, decode_grpc_frame, encode_ndjson_line, decode_ndjson_line,
                   WsOpcode, DecodeResult};

// WebSocket: encode a masked text frame, decode it back
let key = [0x37, 0xFA, 0x21, 0x3D];
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), b"Hello");
assert_eq!(frame[0], 0x81);  // FIN + Text opcode
let Some((fin, op, _mask, payload, _consumed)) = decode_ws_frame(&frame, 1024) else {
    panic!("decode failed");
};
assert!(fin && op == WsOpcode::Text);
assert_eq!(payload.as_slice(), b"Hello");

// SSE: encode an event, decode it back
let sse = encode_sse_event("msg", "1", None, "hello").unwrap();
assert!(matches!(decode_sse_event(sse.as_bytes()),
                 DecodeResult::Complete { consumed, .. } if consumed == sse.len()));

// gRPC-style length-prefixed framing round-trip
let gframe = encode_grpc_frame(false, b"Hello gRPC");
assert_eq!(gframe.len(), 5 + 10);
assert!(decode_grpc_frame(&gframe, 1024).is_some());

// NDJSON
let line = encode_ndjson_line(b"{\"ok\":true}").unwrap();
assert!(decode_ndjson_line(&line, 1024).is_some());
assert!(encode_ndjson_line(b"a\nb").is_err());  // embedded newline rejected
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes, 30/30 tests
maraca audit                       # PASSED ✓ — 2/11 full_spec, 9/9 bounds-only contracts
```
