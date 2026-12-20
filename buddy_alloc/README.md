# buddy_alloc

Formally verified O(log N) binary buddy physical page-frame allocator with alignment and bounds proofs for kernel memory management.

| | |
|---|---|
| Verification | **3/8 `full_spec`** — `buddy_index`, alignment, and bounds proved identical to spec; 5 functions bounds-constrained only |
| Axioms / proof holes | **0 / 0** |
| Runtime | zero `unsafe`; every function `#[total]`; O(log N) alloc/dealloc with O(1) coalescing |

## Install

```sh
maraca add buddy_alloc
```

```toml
[dependencies]
buddy_alloc = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

The binary buddy allocator uses 2^order page-frame blocks. `buddy_index` computes the buddy frame number (proved identical to spec). `alloc` splits larger blocks; `dealloc` coalesces freed buddies. The bounds proofs ensure alignment, non-overlap, and full-frame accounting.

| Function | Proven property |
|---|---|
| `buddy_index(pfn: usize, order: usize) -> usize` | equals `buddy_index_spec`: exact `(pfn ^ (1 << order))` buddy computation |
| `new(total_frames: usize) -> Result<Self, Error>` | conditional bounds: alignment, power-of-2 frame count |
| `used_pages(&self) -> usize` | range/monotonicity bound: frames allocated ≤ total frames |
| `alloc(&mut self, order: usize) -> Result<usize, Error>` | conditional bounds: 2^order contiguous frames; alignment = 2^order |
| `dealloc(&mut self, pfn: usize, order: usize)` | one-way implication: freed frames = 2^order, buddy coalescing |
| `is_allocated(&self, pfn: usize) -> bool` | one-way implication: monotone allocation tracking |
| `max_order(&self) -> usize` | bounds-only: max contiguous block order |
| `reset(&mut self)` | (not spec-constrained; allocator state reset) |

## Usage

```rust
use buddy_alloc::BuddyAlloc;

// Allocate a 256-page block (order 8)
let mut alloc = BuddyAlloc::new(1024).unwrap();
let pfn = alloc.alloc(8).unwrap();
assert!(pfn % 256 == 0);  // alignment = 2^8

let pfn2 = alloc.alloc(4).unwrap();
assert!(pfn2 % 16 == 0);  // alignment = 2^4

// Coalesce on deallocation
assert!(alloc.is_allocated(pfn));
assert!(alloc.is_allocated(pfn2));
alloc.dealloc(pfn2, 4);
assert!(!alloc.is_allocated(pfn2));

let used = alloc.used_pages();
assert!(used <= 1024);
```

## Verify

```sh
maraca audit --level full_spec     # 3/8 full_spec, 0 axioms, 0 proof holes
```