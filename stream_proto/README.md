# stream_proto

Formally verified streaming wire protocol codecs for WebSocket (RFC 6455), SSE (WHATWG event-stream), gRPC-style length-prefixed framing, and NDJSON — all `#[total]`, zero dependencies.

| | |
|---|---|
| Verification | **Partial (Bounds & Shape Contracts)** — **2/11 `full_spec`** (`is_control_opcode`, `opcode_from_u8` have exact value-level contracts); the other 9 have consumed-byte bounds / shape only. Zero axioms, zero proof holes, 30/30 tests pass |
| Axioms / proof holes | **0 / 0** (`maraca shake`: VERIFIED ✔) |
| Runtime | zero `unsafe`, zero panics, zero dependencies |

## Install

```sh
maraca add stream_proto
```

```toml
[dependencies]
stream_proto = "0.1.0"
```

## API and What Is Actually Proven

Types: `WsOpcode` (`Continuation`/`Text`/`Binary`/`Close`/`Ping`/`Pong`), `SseEvent { event_type, id, data, retry_ms }`, `DecodeResult` (`Complete{event, consumed}`/`Incomplete`/`Invalid`), `Error` (`InvalidOpcode`, `ReservedBits`, `PayloadTooLarge`, `CrLfInjection`, `InvalidCompressedFlag`, `EmbeddedNewline`, `InvalidFrame`).

| Function | Formally proved | Test-covered only |
|---|---|---|
| `is_control_opcode(op)` | **full_spec**: exact per-variant truth table | — |
| `opcode_from_u8(b)` | **full_spec**: `Some` iff `b ∈ {0,1,2,8,9,10}` | invalid opcodes rejected |
| `apply_mask(payload, key)` | length ≡ payload length | involution (mask twice = original), empty payload |
| `encode_ws_frame(fin, op, mask, payload)` | output ≥ 2 bytes | FIN/opcode byte, mask bit, 7/16/64-bit length forms |
| `decode_ws_frame(buf, max_payload)` | `consumed ≤ buf.len()` | RSV bits, control-FIN rule, ≤125-byte control payloads, cap, round-trip |
| `encode_sse_event(event, id, retry, data)` | `Ok` ⇒ output ≥ 2 bytes | field layout, multi-line `data:`, CRLF-injection rejection, blank-line terminator |
| `decode_sse_event(buf)` | `Complete ⇒ consumed ≤ buf.len()` | complete vs incomplete buffers |
| `encode_grpc_frame(compressed, payload)` | exact length `5 + payload.len()` (`requires payload < 4 GiB`) | flag byte, big-endian length prefix |
| `decode_grpc_frame(buf, max_len)` | `consumed ≤ buf.len()` | flag > 1 rejected, oversized frame rejected, round-trip |
| `encode_ndjson_line(payload)` | `Ok` ⇒ length ≡ payload + 1 | embedded-newline rejection |
| `decode_ndjson_line(buf, max_len)` | `consumed ≤ buf.len()` | line-length cap, incomplete ⇒ `None` |

Frame *round-trip* correctness and header-rule strictness are regression-tested, not yet proved.

## Usage

```rust
use stream_proto::{encode_ws_frame, decode_ws_frame, encode_grpc_frame, decode_grpc_frame,
                   encode_ndjson_line, decode_ndjson_line, WsOpcode};

// WebSocket: encode a masked text frame, decode it back
let key = [0x37, 0xFA, 0x21, 0x3D];
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), b"Hello");
assert_eq!(frame[0], 0x81);  // FIN + Text
let Some((fin, op, _mask, payload, consumed)) = decode_ws_frame(&frame, 1024) else {
    panic!("decode failed");
};
assert!(fin && op == WsOpcode::Text);
assert_eq!(payload.as_slice(), b"Hello");

// gRPC-style framing round-trip
let gframe = encode_grpc_frame(false, b"Hello gRPC");
assert_eq!(gframe.len(), 5 + 10);
assert!(decode_grpc_frame(&gframe, 1024).is_some());

// NDJSON
let line = encode_ndjson_line(b"{\"ok\":true}").unwrap();
assert!(decode_ndjson_line(&line, 1024).is_some());
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes, 30/30 tests
```