# trie

Formally verified arena-backed byte-prefix Trie with exact insert / get / contains / remove / walk and longest-prefix-match routing — zero pointers, zero recursion, zero `unsafe`.

| | |
|---|---|
| Verification | **100% `full_spec`** — every public function proved equal to the exact arena-trie semantics in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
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
| `new()` | empty trie with root node 0 only: `node_count ≡ 1`, `edge_count ≡ 0`, `len ≡ 0` |
| `len` / `is_empty` / `node_count` / `edge_count` | exact reads of arena counters |
| `find_edge(node, byte)` | equals `find_edge_spec`: exact linear edge-table scan result |
| `walk(key)` | equals `walk_spec`: `Some(node)` iff every key byte has an edge from the current node |
| `get(key)` | equals `get_spec`: `Some(v)` iff walk reaches a value-bearing node |
| `contains(key)` | equals `contains_spec`: `true` iff `get` is `Some` |
| `longest_prefix_match(key)` | equals `lpm_spec`: exact longest-key-prefix `(matched_len, value)` or `None` |
| `insert(key, val)` | equals the `insert_walk_go` relation: full new-arena state pinned; returns old value on overwrite, `None` on insert |
| `remove(key)` | equals `get_spec` result; `None` ⇒ state unchanged; arena invariants preserved |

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
maraca shake --mutate              # proof-level mutation kill rate
maraca audit --level full_spec     # 100% full_spec, 0 axioms, 0 proof holes
```