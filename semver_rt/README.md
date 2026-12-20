# semver_rt

Formally verified SemVer 2.0.0 core parser, lexicographic comparator, and Cargo-style caret/tilde compatibility engine — zero `unsafe`, zero panics.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public function proved equal to the exact SemVer 2.0.0 + Cargo compatibility spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (13/13, `maraca audit --mutate`) |
| Tests passed | **8** (`maraca verify`) |
| Runtime | zero `unsafe`, every function `#[total]` (memory-safe, panic-free) |

## Install

```sh
maraca add semver_rt
```

```toml
[dependencies]
semver_rt = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

SemVer 2.0.0 `MAJOR.MINOR.PATCH` parser and formatter, lexicographic triple comparison, Cargo caret `^req` and tilde `~req` compatibility rules, and checked `u64::MAX`-aware version increments.

| Function | Proven property |
|---|---|
| `SemVer::new(major, minor, patch) -> SemVer` | constructs exact version tuple |
| `cmp_semver(a, b) -> CmpOrd` | equals `cmp_semver_spec`: exact lexicographic (major, minor, patch) comparison |
| `is_lt(a, b) -> bool` | equals `is_lt_spec`: `a < b` lexicographically |
| `is_ge(a, b) -> bool` | equals `is_ge_spec`: `a ≥ b` lexicographically |
| `matches_caret(req, cand) -> bool` | equals Cargo caret rule: `^1.2.3` admits `≥1.2.3, <2.0.0` (leftmost non-zero bump) |
| `matches_tilde(req, cand) -> bool` | equals Cargo tilde rule: `~1.2.3` admits `≥1.2.3, <1.3.0` (minor bump only) |
| `next_major(v) -> Option<SemVer>` | equals checked increment: `Some((major+1, 0, 0))`, `None` iff `major == u64::MAX` |
| `next_minor(v) -> Option<SemVer>` | equals checked increment: `Some((major, minor+1, 0))`, `None` iff `minor == u64::MAX` |
| `next_patch(v) -> Option<SemVer>` | equals checked increment: `Some((major, minor, patch+1))`, `None` iff `patch == u64::MAX` |
| `parse_semver(input: &[u8]) -> Option<SemVer>` | equals `parse_semver_spec`: exact strict SemVer 2.0.0 parser (three dot-separated `u64` decimal components) |
| `format_semver(v) -> Vec<u8>` | equals `format_semver_spec`: exact `"MAJOR.MINOR.PATCH"` byte encoding |

## Usage

```rust
use semver_rt::{SemVer, cmp_semver, matches_caret, matches_tilde, parse_semver, next_minor};

let v = SemVer::new(1, 2, 3);
let cand = SemVer::new(1, 9, 0);

// Cargo caret: ^1.2.3 allows 1.9.9 but not 2.0.0
assert!(matches_caret(v, cand));
assert!(!matches_caret(v, SemVer::new(2, 0, 0)));
assert!(!matches_caret(v, SemVer::new(1, 2, 2))); // below req rejected

// Cargo tilde: ~1.2.3 allows 1.2.9 but not 1.3.0
assert!(matches_tilde(SemVer::new(1, 2, 3), SemVer::new(1, 2, 9)));
assert!(!matches_tilde(v, SemVer::new(1, 3, 0)));

// Strict parser + formatter roundtrip
assert_eq!(parse_semver(b"1.2.3").unwrap(), v);
assert_eq!(format_semver(v).as_slice(), b"1.2.3");

// Overflow-safe increment
assert_eq!(next_major(SemVer::new(u64::MAX, 0, 0)), None);
assert_eq!(next_minor(SemVer::new(1, u64::MAX, 0)), None);
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (13/13)
maraca audit                       # 100% full_spec (11/11), 0 axioms, 0 proof holes
```