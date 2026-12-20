# semver

**100% mathematically spec-verified** (`4/4 full_spec`, `0` axioms, `0` holes, `2/2` proof-level mutants killed = `100.0%`) SemVer 2.0 parser, canonical formatter, lexicographic comparator, and Cargo-style requirement matcher for Rattle.

## Highlights

- **Grammar Pinned Exactly:** `specs/Lib.antt` proves the parser accepts precisely `MAJOR.MINOR.PATCH` with an optional leading `v`, no leading zeros, and `u64` overflow rejection (`parse_comp_spec` / `parse_ver_range_spec`) — `01.2.3`, `1.2`, `1.2.3.4`, and `-1.2.3` are all proved `InvalidFormat`.
- **Full Cargo Requirement Semantics:** `matches` is proved equal to `matches_spec` over clauses `*`, exact, `=`, `^` (including the `^0.1.0` and `^0.0.3` edge cases), `>=`, `<=`, `>`, `<`, and comma-separated AND — whitespace-tolerant, with `Err` exactly on empty/malformed/dangling requirements.
- **Total & Zero-`unsafe`:** every public function is `#[total]` with a value-level `ensures` tying the compiled result (including every error variant) to the AnTT spec.

## Quick Start

Add to `maraca.toml`:

```toml
[dependencies]
semver = "0.3.0"
```

```rust
use semver::{compare, format_version, matches, parse_version, Error, Version};

assert_eq!(parse_version("1.2.3"), Ok(Version { major: 1, minor: 2, patch: 3 }));
assert_eq!(parse_version("v1.2.3").unwrap().major, 1);
assert_eq!(parse_version("01.2.3"), Err(Error::InvalidFormat));
assert_eq!(format_version(Version { major: 1, minor: 2, patch: 3 }), "1.2.3");

assert_eq!(compare(
    Version { major: 1, minor: 0, patch: 0 },
    Version { major: 1, minor: 1, patch: 0 },
), core::cmp::Ordering::Less);

// Cargo-style requirements, incl. caret edge cases
let v = Version { major: 1, minor: 5, patch: 0 };
assert_eq!(matches("^1.2.3", v), Ok(true));           // >=1.2.3, <2.0.0
assert_eq!(matches("^2.0.0", v), Ok(false));
assert_eq!(matches(">=1.0.0, <2.0.0", v), Ok(true));
assert_eq!(matches("^0.0.3", Version { major: 0, minor: 0, patch: 4 }), Ok(false));
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `parse_version(s: &str) -> Result<Version, Error>` | `Ok` exactly when `parse_ver_range_spec` returns tag `0` with exact components; `Err(Empty)` / `Err(InvalidFormat)` / `Err(Overflow)` per tag |
| `format_version(v: Version) -> String` | equals `format_version_spec`: exact canonical decimal ASCII, inverse of `parse_version` modulo leading `v` |
| `compare(a: Version, b: Version) -> Ordering` | equals `compare_spec`: exact lexicographic major → minor → patch ordering |
| `matches(req: &str, v: Version) -> Result<bool, Error>` | equals `matches_spec`: exact wildcard / exact / caret / comparison / comma-AND evaluation; `Err` on empty, malformed, or dangling-operator requirements |

## Verification Summary

| Metric | Result |
|---|---|
| Policy Level | `full_spec` (`4/4` public functions — **100% Fully Spec-Verified**) |
| Axioms / Proof Holes | `0` axioms, `0` holes, `0` unproved modules |
| Proof Mutation Testing | `2/2` mutants killed (`100.0%`) via `maraca audit --mutate` |
| Unit Tests | `11/11` passing |

## License

Apache-2.0 — see the workspace [LICENSE](../LICENSE).