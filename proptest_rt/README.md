# proptest_rt

Formally verified (**21/21 `full_spec ★`**) Property-Based Testing and Fault Injection library for Rattle — SplitMix64 PRNG, monotone shrinkers, property-test runners, deterministic fault injector, and symmetric network partition matrix.

| | |
|---|---|
| Version | `0.2.0` (`maraca.toml`) |
| Policy | `full_spec` (`maraca audit`: **PASSED ✓**) |
| Verification | **100% `full_spec` (21/21)** — every public function mathematically proved against `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** (`maraca verify`) |
| Proof-level mutation kill rate | **100.0%** (19/19, `maraca audit --mutate --max-mutants 48`) |
| Tests | **14/14 passing** (`maraca verify`) |
| Runtime | zero `unsafe`, zero dependencies, deterministic SplitMix64 PRNG |

## Install

```sh
maraca add proptest_rt
```

```toml
[dependencies]
proptest_rt = "0.2.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Exact mathematical specification (`full_spec ★`) |
|---|---|
| `RngState::new(seed)` | `result.state ≡ splitmix64_seed seed` (`seed ^ 0x9E3779B97F4A7C15`) |
| `RngState::next_u64(&mut self)` | exact `splitmix64_advance` state update + exact `splitmix64_mix` output |
| `RngState::gen_bool(&mut self)` | exact LSB of SplitMix64 output (`gen_bool_spec`) + state advance |
| `RngState::gen_range_u64(&mut self, lo, hi)` | exact `gen_range_u64_spec` + `lo ≤ result < hi` |
| `RngState::gen_range_i64(&mut self, lo, hi)` | exact `gen_range_i64_spec` + `lo ≤ℤ result <ℤ hi` |
| `RngState::gen_bytes(&mut self, len)` | exact `gen_bytes_spec len state` + `splitmix64_advance_n` |
| `RngState::gen_ascii_string(&mut self, len)` | exact printable ASCII `gen_ascii_spec len state` (`0x20..=0x7E`) |
| `shrink_u64(val, target)` | exact 64-step halving trace `shrink_u64_spec val target` (`≤ 64` items) |
| `shrink_i64(val)` | exact 64-step signed halving trace `shrink_i64_spec val` |
| `shrink_vec_u64(xs)` | exact proper suffix list `[xs[1..], xs[2..], ..., xs[n-1..]]` (`shrink_vec_spec`) |
| `shrink_step_u64(val, target)` | exact `shrink_step_u64_spec` (`None` iff `val ≡ target`, else `target ≤ next < val`) |
| `run_u64_prop` / `run_pair_u64_prop` | exact seed preservation, trial/shrink bounds, and `failed` biconditional invariant |
| `FaultInjector::new(policy)` | `result.policy ≡ policy` and `result.injected_count ≡ 0` |
| `FaultInjector::decide_fault(&mut self, rng, step)` | exact `decide_fault_injected` decision, budget guard, and RNG advance |
| `FaultInjector::corrupt_byte_at(bytes, off, mask)` | exact `corrupt_byte_at_spec` (XOR at `off`, identity elsewhere) |
| `PartitionTable::new(n)` | `result.partitioned ≡ replicate (n * n) false` |
| `PartitionTable::is_partitioned(&self, a, b)` | exact `is_partitioned_spec` row-major lookup |
| `PartitionTable::isolate_node` / `heal_node` | exact symmetric `set_sym_cell` on both `(a, b)` and `(b, a)` |
| `PartitionTable::heal_all(&mut self)` | exact `replicate (length partitioned) false` |

## Usage

```rust
use proptest_rt::{FaultInjector, FaultKind, FaultPolicy, PartitionTable, PropConfig, RngState, run_u64_prop};

let mut rng = RngState::new(42);
let val = rng.gen_range_u64(0, 1000);
let bytes = rng.gen_bytes(16);

let config = PropConfig { num_trials: 100, max_shrink_steps: 10 };
let result = run_u64_prop(config, 42, |x| x < 500);

let policy = FaultPolicy { rate_ppm: 100_000, max_faults: 5, fault_kind: FaultKind::Drop };
let mut injector = FaultInjector::new(policy);
let _decision = injector.decide_fault(&mut rng, 0);

let mut table = PartitionTable::new(4);
table.isolate_node(0, 1);
assert!(table.is_partitioned(1, 0));
table.heal_all();
```

## Verify

```sh
maraca audit --mutate --max-mutants 48  # 19/19 mutants killed (100.0%) ✔
maraca audit                            # PASSED ✓ (full_spec policy), 21/21 full_spec
maraca verify                           # 14/14 tests, 0 axioms, 0 proof holes
maraca bench                            # run microbenchmarks
```

## License

Apache-2.0 — see [LICENSE](../LICENSE).
