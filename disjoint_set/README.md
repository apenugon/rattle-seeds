# disjoint_set

Formally verified Disjoint-Set Forest (Union-Find) with union-by-rank, path compression, exact connected-component counting, and exact set sizes. Bounded cycle-safe root chases; zero recursion, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (10/10)** — every public function proved equal to the exact spec in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (13/13, `maraca shake --mutate`) |
| Runtime | zero `unsafe`; every function `#[total]` |

## Install

```sh
maraca add disjoint_set
```

```toml
[dependencies]
disjoint_set = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Union-by-rank with path compression over `0..n` (cap `n < 1_000_000_000`); sizes capped at `1_000_000_000`; rank capped at `255`; bounded iterative root chase is cycle-safe.

| Function | Proven property |
|---|---|
| `DisjointSet::new(n) -> DisjointSet` | equals `iota_spec`/`rep_n`: `parent = [0..n)`, `rank = 0`, `size = 1`, `components = n` |
| `len() -> usize` | equals `length self.now.parent` |
| `is_empty() -> bool` | equals `eqb (length parent) 0` |
| `components() -> usize` | equals exact live component counter |
| `is_root(x) -> bool` | equals `is_root_spec parent x`: `x < len && parent[x] == x` |
| `find(x) -> Option<usize>` | equals `find_spec parent x`: bounded root chase; `None` iff `x >= len` |
| `find_compress(x) -> Option<usize>` | equals `find_compress_spec parent x`: path-compresses every node to the root |
| `connected(a, b) -> bool` | equals `connected_spec parent a b`: both in bounds and same root |
| `set_size(x) -> Option<usize>` | equals `set_size_spec parent sizes x`: exact component size of root |
| `union(a, b) -> Option<bool>` | equals `union_spec`: `None` OOB, `Some(false)` already connected, `Some(true)` merged (rank-grown) |

## Usage

```rust
use disjoint_set::DisjointSet;

let mut ds = DisjointSet::new(6);
assert_eq!(ds.len(), 6);
assert_eq!(ds.components(), 6);
assert_eq!(ds.set_size(0), Some(1));

// Merge {0, 1, 2} and {3, 4}
assert_eq!(ds.union(0, 1), Some(true));
assert_eq!(ds.union(1, 2), Some(true));
assert_eq!(ds.union(0, 2), Some(false)); // already connected
assert_eq!(ds.components(), 4);
assert!(ds.connected(0, 2));
assert_eq!(ds.set_size(2), Some(3));

assert_eq!(ds.union(3, 4), Some(true));
assert_eq!(ds.union(2, 4), Some(true));
assert_eq!(ds.components(), 2);
assert_eq!(ds.set_size(3), Some(5));

// Out of bounds returns None
assert_eq!(ds.find(6), None);
assert_eq!(ds.union(0, 6), None);
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (13/13)
maraca audit                       # 100% full_spec (10/10), 0 axioms, 0 proof holes
```