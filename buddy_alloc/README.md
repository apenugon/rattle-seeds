# buddy_alloc

Formally verified O(log N) binary buddy physical page-frame allocator with proved alignment, bounds, and double-free defenses — zero dependencies.

| | |
|---|---|
| Verification | **Partial (safety invariants)** — every public function proved with real AnTT contracts: `alloc`/`dealloc` success implies `ValidBlock` (natural alignment + in-bounds), `buddy_index` exact XOR semantics. No full functional spec equality. Zero axioms, zero proof holes |
| Axioms / proof holes | **0 / 0** (`maraca shake`: VERIFIED ✔) |
| Runtime | zero `unsafe`, zero panics (`#[total]`), zero dependencies |

## Install

```sh
maraca add buddy_alloc
```

```toml
[dependencies]
buddy_alloc = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

Specs pin `MaxOrder = 20`, `ValidOrder o = o ≤ MaxOrder`, and `ValidBlock total pfn order = (pfn % 2^order ≡ 0) × (pfn + 2^order ≤ total)`.

| Function | Proven property |
|---|---|
| `buddy_index(pfn, order)` | equals `buddy_spec`: exact `pfn ⊕ 2^order` buddy XOR |
| `BuddyAllocator::new(max_order)` | manages exactly `2^max_order` pages; `Err` on invalid capacity |
| `total_pages` / `free_pages` / `used_pages` | accounting: `used + free ≤ total` |
| `alloc(order)` | `Some(pfn)` ⇒ `order ≤ max_order ∧ ValidBlock total_pages pfn order` — PFN naturally aligned and in bounds, split in O(log N) |
| `dealloc(pfn, order)` | `Ok` ⇒ same `ValidBlock` invariant holds post-coalesce; `Err` tags `InvalidOrder` / `UnalignedBlock` / `OutOfBounds` / `DoubleFree` / `InvalidCapacity` |
| `is_allocated(pfn, order)` | `true` ⇒ `ValidBlock` invariant on the current state |

## Usage

```rust
use buddy_alloc::{buddy_index, BuddyAllocator, Error};

let mut ba = BuddyAllocator::new(10).unwrap();   // 1024 pages
assert_eq!(ba.total_pages(), 1024);

let a = ba.alloc(0).unwrap();                    // one 4 KiB page
let b = ba.alloc(0).unwrap();
assert_eq!(buddy_index(a, 0), b);                // exact buddy pair
assert_eq!(ba.free_pages(), 1022);

ba.dealloc(a, 0).unwrap();
assert_eq!(ba.dealloc(a, 0), Err(Error::DoubleFree));
ba.dealloc(b, 0).unwrap();
assert_eq!(ba.free_pages(), 1024);

let full = ba.alloc(10).unwrap();                // whole address space
assert_eq!(ba.free_pages(), 0);
assert!(ba.alloc(0).is_none());
```

## Verify

```sh
maraca shake --brief               # VERIFIED ✔ — 0 axioms, 0 proof holes
```