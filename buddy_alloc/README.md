# `buddy_alloc`

Formally verified (**8/8 `full_spec`**) O(log N) binary buddy physical page-frame allocator for Rattle, with exact AnTT state-transition proofs for initialization, buddy XOR indexing, order lookup, block splitting, buddy coalescing, double-free rejection, and free-page accounting.

| Metric | Value |
|---|---|
| Version | `0.2.0` (`maraca.toml`) |
| Verification | **100% `full_spec` (8/8)** — `0` axioms, `0` proof holes |
| Policy | `full_spec` (`require_proved = true`) |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca audit --mutate`) |
| Dependencies | None (zero-dep) |

## Installation

```bash
maraca add buddy_alloc
```

## Public API & Formal Contracts

Every public function carries machine-checked AnTT contracts in [`specs/Lib.antt`](specs/Lib.antt):

- `pub fn buddy_index(pfn: usize, order: usize) -> usize` — proved `≡ bit_xor pfn (2 ^ order)` for `order <= 20`.
- `BuddyAllocator::new(max_order: usize) -> Result<BuddyAllocator, Error>` — proved exact: returns `Err(Error::InvalidCapacity)` iff `max_order > 20`; otherwise initializes `total_pages = free_pages = 2^max_order`, `init_node_state_spec`, and `init_free_lists_spec`.
- `BuddyAllocator::total_pages(&self) -> usize` — proved `≡ self.now.total_pages`.
- `BuddyAllocator::free_pages(&self) -> usize` — proved `≡ self.now.free_pages`.
- `BuddyAllocator::used_pages(&self) -> usize` — proved `≡ used_pages_spec self.now.total_pages self.now.free_pages` (saturating `total_pages - free_pages`).
- `BuddyAllocator::alloc(&mut self, order: usize) -> Option<usize>` — proved exact against `alloc_spec` (exact `Option<pfn>`, exact `free_pages`, exact `node_state` split transitions, exact `free_lists`, and `ValidBlock` alignment/bounds).
- `BuddyAllocator::dealloc(&mut self, pfn: usize, order: usize) -> Result<(), Error>` — proved exact against `dealloc_spec` across `Ok(())` (exact buddy coalescing + `free_pages`) and all 5 error paths (`InvalidOrder`, `InvalidCapacity`, `UnalignedBlock`, `OutOfBounds`, `DoubleFree`).
- `BuddyAllocator::is_allocated(&self, pfn: usize, order: usize) -> bool` — proved `≡ is_allocated_spec ...`.

## Usage

```rust
use buddy_alloc::{buddy_index, BuddyAllocator, Error};

let mut ba = BuddyAllocator::new(10).unwrap(); // 1024 pages (4 MiB)
let a = ba.alloc(0).unwrap();
let b = ba.alloc(0).unwrap();
assert_eq!(buddy_index(a, 0), b);
assert!(ba.is_allocated(a, 0));

ba.dealloc(a, 0).unwrap();
assert_eq!(ba.dealloc(a, 0), Err(Error::DoubleFree));
ba.dealloc(b, 0).unwrap(); // coalesces back up to order 10
assert_eq!(ba.free_pages(), 1024);
```

## Verify Locally

```bash
maraca audit --mutate  # 100% proof-level mutation kill rate (9/9), 0 axioms, 0 proof holes
maraca verify          # 8/8 full_spec, VERIFIED ✔, tests passed
maraca bench           # run microbenchmarks
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
