# stream_proto

Formally verified streaming wire protocol codecs for **WebSocket (RFC 6455)**,
**SSE (WHATWG event-stream)**, **gRPC-style length-prefixed framing**, and
**NDJSON** — every public function `#[total]` (memory-safe, panic-free) with a
machine-checked AnTT contract.

```toml
# maraca.toml
[dependencies]
stream_proto = "0.1.0"
```

Zero dependencies. Part of
[rattle-seeds](https://github.com/apenugon/rattle-seeds): zero-overhead,
`#[total]` Rattle seeds with every public function machine-checked in AnTT
(`0` axioms, `0` proof holes).

## Public API

### Types

| Item | Description |
| --- | --- |
| `WsOpcode` | RFC 6455 opcodes: `Continuation`, `Text`, `Binary`, `Close`, `Ping`, `Pong` |
| `SseEvent` | parsed SSE event: `event_type`, `id`, `data`, `retry_ms` |
| `DecodeResult` | SSE decode outcome: `Complete { event, consumed }`, `Incomplete`, `Invalid` |
| `Error` | `InvalidOpcode`, `ReservedBits`, `PayloadTooLarge`, `CrLfInjection`, `InvalidCompressedFlag`, `EmbeddedNewline`, `InvalidFrame` |

### WebSocket (RFC 6455)

| Item | Description |
| --- | --- |
| `is_control_opcode(WsOpcode) -> bool` | control-frame classification |
| `opcode_from_u8(u8) -> Option<WsOpcode>` | validated opcode decoding |
| `apply_mask(&[u8], &[u8; 4]) -> Vec<u8>` | cyclic XOR masking (involution) |
| `encode_ws_frame(fin, opcode, mask_key, payload) -> Vec<u8>` | frame encoder with 7-bit / 16-bit / 64-bit length forms |
| `decode_ws_frame(buf, max_payload) -> Option<(fin, opcode, mask_key, payload, consumed)>` | strict frame decoder: RSV-bit check, control-FIN rule, ≤125-byte control payloads, `max_payload` cap, bounds-checked slicing |

### SSE (WHATWG event-stream)

| Item | Description |
| --- | --- |
| `encode_sse_event(event, id, retry_ms, data) -> Result<String, Error>` | event-stream encoder; rejects CR/LF injection in `event`/`id`; splits multi-line `data` into `data:` lines |
| `decode_sse_event(buf) -> DecodeResult` | incremental decoder: `event:`/`id:`/`retry:`/`data:` fields, blank-line event terminator |

### gRPC-style framing

| Item | Description |
| --- | --- |
| `encode_grpc_frame(compressed, payload) -> Vec<u8>` | 5-byte length-prefixed frame (`requires payload < 4 GiB`) |
| `decode_grpc_frame(buf, max_frame_len) -> Option<(compressed, payload, consumed)>` | decoder with flag validation (0/1), size cap, bounds-checked slicing |

### NDJSON

| Item | Description |
| --- | --- |
| `encode_ndjson_line(payload) -> Result<Vec<u8>, Error>` | appends `\n`; rejects embedded newlines |
| `decode_ndjson_line(buf, max_line_len) -> Option<(line, consumed)>` | newline-terminated line decode with length cap |

## What Is Formally Proved vs. Tested

`maraca shake` status: **VERIFIED ✔** — `proved: true`, `0` axioms,
`0` unproved modules, `0` proof holes, bazel build/test ok, 30/30 tests passed.

**Spec compliance: 2/11 `full_spec` — Partial (Bounds & Shape Contracts).**
Two functions have exact functional contracts (`is_control_opcode`'s per-variant
table and `opcode_from_u8`'s exhaustive accept/reject characterization); the
other 9 are proved only with consumed-byte bounds, one-sided result
elimination, or length/shape properties. Frame *round-trip* correctness and
header-rule strictness are regression-tested, not yet proved.

| Property | Formally proved (AnTT contract) | Test-covered only |
| --- | --- | --- |
| Totality | ✔ All fns `#[total]`: memory-safe, panic-free, zero unchecked casts | — |
| `is_control_opcode` | ✔ **full_spec**: exact per-variant truth table | — |
| `opcode_from_u8` | ✔ **full_spec**: `Some` only for 0/1/2/8/9/10; `None` otherwise (iff) | invalid opcodes rejected |
| `apply_mask` | result length ≡ payload length | involution (mask twice = original); empty payload |
| `encode_ws_frame` | output ≥ 2 bytes | FIN/opcode byte, mask bit, 7/16/64-bit length forms, masked payload bytes |
| `decode_ws_frame` | `consumed ≤ buf.len()` (bounds-checked slice) | RSV bits, invalid opcode, control-FIN rule, ≤125-byte control payloads, `max_payload` cap, round-trip with mask |
| `encode_sse_event` | `Ok ⇒ output ≥ 2` | `event:`/`id:`/`retry:`/`data:` layout; multi-line `data:` splitting; CRLF-injection rejection; blank-line terminator |
| `decode_sse_event` | `Complete ⇒ consumed ≤ buf.len()` | complete vs. incomplete buffers; field parsing |
| `encode_grpc_frame` | exact length `5 + payload.len()` (`requires payload < 4 GiB`) | compressed flag byte; length-prefix big-endian layout |
| `decode_grpc_frame` | `consumed ≤ buf.len()` | flag > 1 rejected; oversized frame rejected; round-trip; short buffer rejected |
| `encode_ndjson_line` | `Ok ⇒ output length ≡ payload length + 1` | embedded-newline rejection; empty payload |
| `decode_ndjson_line` | `consumed ≤ buf.len()` | max-line-length cap; incomplete buffer ⇒ `None`; empty line |

## Usage

```rust
// WebSocket: encode a masked text frame, then decode it back.
let key = [0x37, 0xFA, 0x21, 0x3D];
let frame = encode_ws_frame(true, WsOpcode::Text, Some(&key), b"Hello");
let Some((fin, op, _mask, payload, consumed)) = decode_ws_frame(&frame, 1024) else {
    return Err(Error::InvalidFrame);
};
assert_eq!(consumed, frame.len());

// SSE: encode an event, decode it from the stream.
let wire = encode_sse_event("msg", "1", None, "hello")?;
assert_eq!(decode_sse_event(b"event: msg\ndata: hello\n\n"),
           DecodeResult::Complete { /* consumed == wire.len() */ }); // complete at the blank-line terminator

// gRPC-style framing round-trip.
let gframe = encode_grpc_frame(false, b"Hello gRPC");
let Some((_compressed, decoded, _)) = decode_grpc_frame(&gframe, 1024) else {
    return Err(Error::InvalidFrame);
};

// NDJSON.
let line = encode_ndjson_line(b"{\"ok\":true}")?;
assert!(decode_ndjson_line(&line, 1024).is_some());
```

## Verification

```console
$ maraca shake --brief
...
  Status:          VERIFIED ✔
  proved           : true
  axioms           : 0
  proof holes      : 0
  tests passed     : 30
  spec compliance  : 2/11 full_spec — Partial (Bounds & Shape Contracts)
```

## License

Apache-2.0. See [LICENSE](../LICENSE).