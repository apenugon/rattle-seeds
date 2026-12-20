# `semver_rt`

Formally verified SemVer 2.0.0 core parser, lexicographic comparator, Cargo-style caret (`^`) / tilde (`~`) compatibility engine, checked increments, and decimal formatter for Rattle.

## Highlights

- **11/11 `full_spec ★` — Fully Spec-Verified** (`0` axioms, `0` proof holes, **`100.0%` proof-mutation kill rate** via `maraca shake --mutate`).
- **Complete mathematical specs in `specs/Lib.antt`:**
  - `SemVer::new`, `cmp_semver`, `is_lt`, `is_ge`: exact lexicographic ordering over `(major, minor, patch)`.
  - `matches_caret`: exact Cargo `^req` semantics (`^0.0.z` exact pin, `^0.y.z` minor lock, `^x.y.z` major lock).
  - `matches_tilde`: exact Cargo `~req` semantics (`major == req.major && minor == req.minor && patch >= req.patch`).
  - `next_major` / `next_minor` / `next_patch`: exact checked increments returning `None` on `u64::MAX`.
  - `parse_semver`: strict SemVer 2.0.0 parser rejecting leading zeros (`01.2.3`), empty fields, trailing garbage, non-digits, and `u64` overflow.
  - `format_semver`: exact minimal decimal ASCII serialization `MAJOR.MINOR.PATCH`.

## Quick Start

```toml
# maraca.toml
[dependencies]
semver_rt = "0.1.0"
```

```rust
use semver_rt::{SemVer, format_semver, matches_caret, parse_semver};

let req = parse_semver(b"1.2.3").unwrap();
assert!(matches_caret(req, SemVer::new(1, 5, 0)));
assert!(!matches_caret(req, SemVer::new(2, 0, 0)));
assert_eq!(format_semver(req).as_slice(), b"1.2.3");
```
