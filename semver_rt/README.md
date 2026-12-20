# semver_rt

Formally verified SemVer 2.0.0 core parser, lexicographic comparator, and Cargo-style caret (`^`) / tilde (`~`) compatibility engine. `u64`-checked increments reject overflow exactly. Zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (11/11)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add semver_rt
```

```toml
[dependencies]
semver_rt = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Strict SemVer 2.0.0 numeric identifiers (no leading zeros unless `"0"`, `u64`-bounded) parsed from the exact `find_dot_spec` grammar; caret/tilde rules pinned to Cargo semantics; serialization is minimal decimal ASCII (`nat_digits_spec`).

| Function | Proven property |
|---|---|
| `SemVer::new(major, minor, patch) -> SemVer` | constructor: fields set exactly |
| `cmp_semver(a, b) -> CmpOrd` | equals `cmp_semver_spec`: exact lexicographic `MAJOR.MINOR.PATCH` order |
| `is_lt(a, b) -> bool` | equals `is_lt_spec`: `cmp ≡ Less` |
| `is_ge(a, b) -> bool` | equals `is_ge_spec`: not strictly less |
| `matches_caret(req, cand) -> bool` | equals `matches_caret_spec`: Cargo `^req` compatibility rule |
| `matches_tilde(req, cand) -> bool` | equals `matches_tilde_spec`: Cargo `~req` compatibility rule |
| `next_major(v) / next_minor(v) / next_patch(v) -> Option<SemVer>` | equal `next_*_spec`: `u64::MAX`-aware bump (returns `None` on overflow) |
| `parse_semver(input) -> Option<SemVer>` | equals `parse_semver_spec`: strict `MAJOR.MINOR.PATCH`, rejects leading zeros & overflow |
| `format_semver(v) -> Vec<u8>` | equals `format_semver_spec`: minimal decimal ASCII serialization |

## Usage

```rust
use semver_rt::{cmp_semver, matches_caret, parse_semver, SemVer};

assert_eq!(parse_semver(b"1.2.3"), Some(SemVer::new(1, 2, 3)));
assert_eq!(parse_semver(b"01.2.3"), None); // leading zero rejected

assert_eq!(cmp_semver(SemVer::new(1, 0, 0), SemVer::new(2, 0, 0)), semver_rt::CmpOrd::Less);

// Cargo caret: ^1.2.3 matches 1.x but not 2.x
assert!(matches_caret(SemVer::new(1, 2, 3), SemVer::new(1, 9, 0)));
assert!(!matches_caret(SemVer::new(1, 2, 3), SemVer::new(2, 0, 0)));
```

## Verify

```sh
maraca audit --level full_spec     # 100% full_spec (11/11), 0 axioms, 0 proof holes
```