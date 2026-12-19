# semver

A formally verified, zero-dependency [Rattle](https://github.com/apenugon/rattle) 0.1.0 library seed implementing a **SemVer 2.0** parser, comparator, and Cargo-style requirement matcher.

## API

| Function | Description |
|---|---|
| `parse_version(s: &str) -> Result<Version, Error>` | Parse `MAJOR.MINOR.PATCH` (optional leading `v`) |
| `format_version(v: Version) -> String` | Format as `"MAJOR.MINOR.PATCH"` |
| `compare(a: Version, b: Version) -> Ordering` | Lexicographic ordering (major → minor → patch) |
| `matches(req: &str, v: Version) -> Result<bool, Error>` | Cargo-style requirement matcher |

Supported requirement syntax: `*`, exact (`1.2.3`), `=`, `^` (Cargo caret:
`^1.2.3` → `>=1.2.3, <2.0.0`; `^0.1.0` → `>=0.1.0, <0.2.0`; `^0.0.3` → `==0.0.3`),
`>=`, `<=`, `>`, `<`, and comma-separated clauses (AND).

Errors: `Empty`, `InvalidFormat`, `Overflow`, `InvalidRequirement`.

## Verification

Every function is marked `#[total]` and mechanically verified with AnTT
(zero panics, zero axioms, zero proof holes):

```
maraca shake --brief
```

Tests cover parse/format round-trips, ordering, all caret edge cases,
range clauses, and error paths.

## License

Apache-2.0 — see [LICENSE](LICENSE).