# diff_lcs

Formally verified sequence-comparison and edit-distance algorithms: longest common prefix/suffix, Hamming distance, subsequence matching, O(m)-space LCS length, O(m)-space Levenshtein edit distance, and a bounded edit-distance predicate with proved-sound O(1) length-gap pruning.

| | |
|---|---|
| Verification | **100% `full_spec` (7/7)** — every public function proved bit-for-bit equal to the exact textbook recurrence in `specs/Lib.antt` |
| Axioms / proof holes | **0 / 0** |
| AnTT proof-level mutation kill rate | **100%** (9/9, `maraca shake --mutate`) |
| Runtime | zero `unsafe`, O(m) auxiliary space for LCS/Levenshtein |

## Install

```sh
maraca add diff_lcs
```

```toml
[dependencies]
diff_lcs = "0.1.0"
```

## Proven API (`specs/Lib.antt`)

| Function | Proven property |
|---|---|
| `common_prefix_len(a, b) -> usize` | equals `lcp_spec`: exact length of the longest common byte prefix |
| `common_suffix_len(a, b) -> usize` | equals `lcsuf_spec`: exact length of the longest common byte suffix |
| `hamming_distance(a, b) -> Option<usize>` | equals `hamming_spec`: exact position-wise differing-byte count; `None` iff lengths differ |
| `is_subsequence(needle, haystack) -> bool` | equals `is_subseq_spec`: exact greedy subsequence predicate |
| `lcs_len(a, b) -> usize` | equals `lcs_len_spec`: exact LCS length proved equal to the textbook recursive DP recurrence (`lcs_dp`) |
| `levenshtein(a, b) -> usize` | equals `levenshtein_spec`: exact edit distance proved equal to the textbook recursive insert/delete/replace recurrence (`lev_dp`) |
| `edit_distance_within(a, b, max_dist) -> bool` | equals `edit_distance_within_spec`: true iff `levenshtein(a, b) ≤ max_dist`, with sound O(1) length-gap pruning (`|len(a) − len(b)| > max_dist` → false) |

## Usage

```rust
use diff_lcs::{
    common_prefix_len, edit_distance_within, hamming_distance, levenshtein, lcs_len,
};

assert_eq!(common_prefix_len(b"maraca_core", b"maraca_planner"), 7);
assert_eq!(hamming_distance(b"karolin", b"kathrin"), Some(3));
assert_eq!(hamming_distance(b"abc", b"abcd"), None); // lengths differ

// Classic vectors, each proved equal to the exact recurrence
assert_eq!(lcs_len(b"AGGTAB", b"GXTXAYB"), 4);      // "GTAB"
assert_eq!(levenshtein(b"kitten", b"sitting"), 3);
assert_eq!(levenshtein(b"saturday", b"sunday"), 3);

// Bounded threshold with length-gap pruning
assert!(edit_distance_within(b"kitten", b"sitting", 3));
assert!(!edit_distance_within(b"kitten", b"sitting", 2));
assert!(!edit_distance_within(b"short", b"much_longer_string", 3));
```

## Verify

```sh
maraca shake --mutate              # 100% proof-level mutation kill rate (9/9)
maraca audit                       # 100% full_spec (7/7), 0 axioms, 0 proof holes
```