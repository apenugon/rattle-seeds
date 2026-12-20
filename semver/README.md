# semver

Formally verified SemVer 2.0 parser, formatter, lexicographic comparator, and Cargo-style requirement matcher.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved bit-for-bit equal to the exact spec in `specs/Lib.antt` (4/4) |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (`maraca shake --mutate`) |
| Runtime | zero `unsafe` |

## Install

```sh
maraca add semver
```

```toml
[dependencies]
semver = "0.3.0"
```

## Proven API (`specs/Lib.antt`)

Grammar pinned exactly: strict `MAJOR.MINOR.PATCH` with optional leading `v`, no leading zeros, `u64` overflow rejection; requirement clauses `*`, exact, `=`, `^` (full Cargo caret semantics), `>=`, `<=`, `>`, `<`, and comma-separated AND clauses.

| Function | Proven property |
|---|---|
| `parse_version(s) -> Result<Version, Error>` | equals `parse_comp_spec`-backed parse: exact `MAJOR.MINOR.PATCH` (optional `v`), rejects empty, wrong arity, non-digits, leading zeros (`01.2.3`), `Overflow` |
| `format_version(v) -> String` | equals `format_version_spec`: exact canonical decimal ASCII rendering (exact inverse of `parse_version` modulo `v`) |
| `compare(a, b) -> Ordering` | equals `compare_spec`: exact lexicographic major → minor → patch ordering |
| `matches(req, v) -> Result<bool, Error>` | equals `matches_spec`: exact wildcard / exact / caret / comparison / comma-clause evaluation; `Err` on empty, malformed, or dangling-operator requirements |

## Usage

```rust
use semver::{compare, matches, parse_version, format_version, Version};

assert_eq!(parse_version("1.2.3"), Ok(Version { major: 1, minor: 2, patch: 3 }));
assert_eq!(parse_version("v1.2.3").unwrap().major, 1);
assert_eq!(parse_version("01.2.3").unwrap_err(), Error::InvalidFormat);
assert_eq!(format_version(Version { major: 1, minor: 2, patch: 3 }), "1.2.3");

assert_eq!(compare(
    Version { major: 1, minor: 0, patch: 0 },
    Version { major: 1, minor: 1, patch: 0 },
), core::cmp::Ordering::Less);

// Cargo-style requirements, incl. exact caret edge cases
let v = Version { major: 1, minor: 5, patch: 0 };
assert_eq!(matches("^1.2.3", v), Ok(true));    // >=1.2.3, <2.0.0
assert_eq!(matches("^2.0.0", v), Ok(false));
assert_eq!(matches(">=1.0.0, <2.0.0", v), Ok(true));
assert_eq!(matches(">=1.0.0, <1.5.0", v), Ok(false));

// Caret on 0.x and 0.0.x
assert_eq!(matches("^0.1.0", Version { major: 0, minor: 1, patch: 9 }), Ok(true));
assert_eq!(matches("^0.0.3", Version { major: 0, minor: 0, patch: 4 }), Ok(false));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```