# trie

Formally verified arena-backed byte-prefix Trie with exact insert / get / contains / remove / walk and longest-prefix-match routing — zero pointers, zero recursion, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec` (12/12)** — every public function proved equal to the exact arena-trie semantics in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (13/13, `maraca audit --mutate`) |
| Tests passed | **1** (`maraca verify`) |
| Runtime | zero `unsafe`, zero recursion, zero panics (`#[total]`) |

## Install

```sh
maraca add trie
```

```toml
[dependencies]
trie = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Nodes and byte edges live in contiguous SoA vectors; every function is proved against the exact edge-scan (`find_edge_go`) and insertion-walk (`insert_walk_go`) relations.

| Function | Proven property |
|---|---|
| `Trie::new() -> Trie` | empty trie with root node 0 only: `node_count ≡ 1`, `edge_count ≡ 0`, `len ≡ 0` |
| `len(&self) -> usize` | exact arena counter of stored key-value pairs |
| `is_empty(&self) -> bool` | equals `len == 0` |
| `node_count(&self) -> usize` | exact arena node counter |
| `edge_count(&self) -> usize` | exact arena edge counter |
| `find_edge(&self, node: usize, b: u8) -> Option<usize>` | equals `find_edge_spec`: exact linear edge-table scan result |
| `walk(&self, key: &[u8]) -> Option<usize>` | equals `walk_spec`: `Some(node)` iff every key byte has an edge from the current node |
| `get(&self, key: &[u8]) -> Option<u64>` | equals `get_spec`: `Some(v)` iff walk reaches a value-bearing node |
| `contains(&self, key: &[u8]) -> bool` | equals `contains_spec`: `true` iff `get` is `Some` |
| `longest_prefix_match(&self, key: &[u8]) -> Option<(usize, u64)>` | equals `lpm_spec`: exact longest-key-prefix `(matched_len, value)` or `None` |
| `insert(&mut self, key: &[u8], val: u64) -> Option<u64>` | equals the `insert_walk_go` relation: full new-arena state pinned; returns old value on overwrite, `None` on insert |
| `remove(&mut self, key: &[u8]) -> Option<u64>` | equals `get_spec` result; `None` ⇒ state unchanged; arena invariants preserved |

## Usage

```rust
use trie::Trie;

let mut t = Trie::new();
t.insert(b"/api", 1);
t.insert(b"/api/v1", 2);
t.insert(b"/api/v1/seeds", 3);

// Longest-prefix-match HTTP routing
assert_eq!(t.longest_prefix_match(b"/api/v1/seeds/sha256"), Some((13, 3)));
assert_eq!(t.longest_prefix_match(b"/api/v1/other"), Some((7, 2)));
assert_eq!(t.longest_prefix_match(b"/static/logo.png"), None);

assert_eq!(t.insert(b"/api/v1", 20), Some(2));  // overwrite returns old value
assert_eq!(t.remove(b"/api/v1"), Some(20));
assert!(!t.contains(b"/api/v1"));
```

## Verify

```sh
maraca audit --mutate              # 100% proof-level mutation kill rate (13/13)
maraca audit                       # 100% full_spec (12/12), 0 axioms, 0 proof holes
```