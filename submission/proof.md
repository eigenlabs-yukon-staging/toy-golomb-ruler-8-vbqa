# Optimal 8-Mark Golomb Ruler of Length 34

**Marks:** `0, 1, 4, 9, 15, 22, 32, 34`  
**Length:** `34`

## Verification Against `rules.md`

1. **Mark count:** There are exactly 8 marks: `a1 = 0, a2 = 1, a3 = 4, a4 = 9, a5 = 15, a6 = 22, a7 = 32, a8 = 34`.
2. **Integrality, start, monotonicity, and bound:** All 8 marks are integers, `a1 = 0`, `0 < 1 < 4 < 9 < 15 < 22 < 32 < 34` is strictly increasing, and the largest mark is `a8 = 34 <= 1000`.
3. **Consecutive gaps:** `1, 3, 5, 6, 7, 10, 2` (sum `1 + 3 + 5 + 6 + 7 + 10 + 2 = 34`).
4. **All 28 pairwise differences are distinct:**

| Pair `(a_i, a_j)` | Difference `a_j - a_i` | Pair `(a_i, a_j)` | Difference `a_j - a_i` |
| --- | ---: | --- | ---: |
| `(0, 1)` | 1 | `(4, 15)` | 11 |
| `(0, 4)` | 4 | `(4, 22)` | 18 |
| `(0, 9)` | 9 | `(4, 32)` | 28 |
| `(0, 15)` | 15 | `(4, 34)` | 30 |
| `(0, 22)` | 22 | `(9, 15)` | 6 |
| `(0, 32)` | 32 | `(9, 22)` | 13 |
| `(0, 34)` | 34 | `(9, 32)` | 23 |
| `(1, 4)` | 3 | `(9, 34)` | 25 |
| `(1, 9)` | 8 | `(15, 22)` | 7 |
| `(1, 15)` | 14 | `(15, 32)` | 17 |
| `(1, 22)` | 21 | `(15, 34)` | 19 |
| `(1, 32)` | 31 | `(22, 32)` | 10 |
| `(1, 34)` | 33 | `(22, 34)` | 12 |
| `(4, 9)` | 5 | `(32, 34)` | 2 |

Sorted list of all 28 pairwise differences:

`1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 21, 22, 23, 25, 28, 30, 31, 32, 33, 34`

Every integer in this sorted list is strictly greater than the preceding one, so all `C(8, 2) = 28` pairwise differences are distinct. The 6 positive integers in `{1, ..., 34}` not realized as differences are `16, 20, 24, 26, 27, 29` (`28 + 6 = 34`).

## How the Ruler Was Found and Verified Optimal

We found this ruler by exhaustive branch-and-bound backtracking over strictly increasing 8-mark sequences starting at `0`, tracking realized differences in a bitmask and pruning branches where `last + sum_of_smallest_remaining_unused_gaps > max_len`, and cross-checked with a nested-loop C enumeration without lower-bound pruning (filtering only prefix difference collisions) over all ordered 8-mark sequences up to length `L`. Both searches confirm:

- `L <= 33`: `0` valid 8-mark Golomb rulers (proving no shorter 8-mark Golomb ruler exists).
- `L <= 34`: exactly `2` ordered 8-mark Golomb rulers, which are mirror reflections of each other: `[0, 1, 4, 9, 15, 22, 32, 34]` and `[0, 2, 12, 19, 25, 30, 33, 34]`.

Thus `[0, 1, 4, 9, 15, 22, 32, 34]` is a valid 8-mark Golomb ruler of optimal length `34`, matching the `golomb_gate` check inputs in `submission/submission.json`.
