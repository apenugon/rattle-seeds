# base64

A formally verified, zero-dependency [Rattle](https://github.com/apenugon/rattle) 0.1.0 library seed implementing **RFC 4648 standard Base64** encoding and decoding.

## API

| Function | Description |
|---|---|
| `encode(data: &[u8]) -> String` | Encode bytes as a padded Base64 string |
| `decode(input: &[u8]) -> Result<Vec<u8>, Error>` | Decode a Base64 string (padded or unpadded) |
| `decode_str(s: &str) -> Result<Vec<u8>, Error>` | Decode a `&str` as Base64 |
| `encoded_len(n: usize) -> usize` | Unpadded encoded length of `n` bytes: `ceil(4n/3)` |

Errors: `InvalidLength`, `InvalidCharacter`, `InvalidPadding`.

## Verification

Every function is marked `#[total]` and mechanically verified with AnTT
(zero panics, zero axioms, zero proof holes):

```
maraca shake --brief
```

The test suite covers all RFC 4648 §10 test vectors, a full 0..=255 binary
round-trip, and the three error classes.

## License

Apache-2.0 — see [LICENSE](LICENSE).