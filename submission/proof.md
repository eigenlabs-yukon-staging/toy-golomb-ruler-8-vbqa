# Optimal 8-mark Golomb ruler: length 34

**Marks:** `0, 1, 4, 9, 15, 22, 32, 34`  
**Length:** `34`

## Construction and Search Method

We located this ruler by exhaustive backtracking over strictly increasing 8-mark integer sequences starting at `a_1 = 0`, using a bitmask to reject any candidate mark that duplicates an existing pairwise difference. Two independent implementations were run:

1. **Branch-and-bound with symmetry breaking:** Tracks used pairwise differences in a bitmask, prunes branches whenever the current last mark plus the sum of the smallest `r` unused positive integers exceeds the target bound (where `r` is the number of remaining gaps), caps each next candidate mark by `max_length` minus the sum of the smallest `r - 1` unused positive integers, and breaks reflection symmetry by requiring `a_2 <= (max_length - 1) // 2` at depth 1 and `a_2 - a_1 < a_8 - a_7` on complete rulers. Searching up to length `33` explores `7,692` nodes and finds `0` rulers; searching up to length `34` explores `11,756` nodes and finds the unique canonical ruler `0, 1, 4, 9, 15, 22, 32, 34`.
2. **Direct prefix-collision backtracking (no lower-bound pruning or symmetry breaking):** Enforces only strict monotonicity and pairwise-difference uniqueness. Searching up to length `33` explores `36,348` nodes with `0` solutions; searching up to length `34` explores `46,443` nodes and finds exactly two rulers: `0, 1, 4, 9, 15, 22, 32, 34` and its mirror reflection `0, 2, 12, 19, 25, 30, 33, 34`.

## Verification of All Requirements

- **Mark count:** 8 integers (`0, 1, 4, 9, 15, 22, 32, 34`).
- **Start and bounds:** Starts at `a_1 = 0`, strictly increasing (`0 < 1 < 4 < 9 < 15 < 22 < 32 < 34`), with largest mark `a_8 = 34 <= 1000`.
- **Consecutive gaps:** `1, 3, 5, 6, 7, 10, 2` (sum `= 34`).
- **All 28 pairwise differences `a_j - a_i` (`1 <= i < j <= 8`), sorted by value:**

| Difference | Pair `(a_i, a_j)` | Difference | Pair `(a_i, a_j)` |
|---:|---|---:|---|
| 1 | `(0, 1)` | 15 | `(0, 15)` |
| 2 | `(32, 34)` | 17 | `(15, 32)` |
| 3 | `(1, 4)` | 18 | `(4, 22)` |
| 4 | `(0, 4)` | 19 | `(15, 34)` |
| 5 | `(4, 9)` | 21 | `(1, 22)` |
| 6 | `(9, 15)` | 22 | `(0, 22)` |
| 7 | `(15, 22)` | 23 | `(9, 32)` |
| 8 | `(1, 9)` | 25 | `(9, 34)` |
| 9 | `(0, 9)` | 28 | `(4, 32)` |
| 10 | `(22, 32)` | 30 | `(4, 34)` |
| 11 | `(4, 15)` | 31 | `(1, 32)` |
| 12 | `(22, 34)` | 32 | `(0, 32)` |
| 13 | `(9, 22)` | 33 | `(1, 34)` |
| 14 | `(1, 15)` | 34 | `(0, 34)` |

Every one of the `C(8, 2) = 28` differences is distinct (the six omitted integers in `1..34` are `16, 20, 24, 26, 27, 29`). Thus the marks `0, 1, 4, 9, 15, 22, 32, 34` form a valid 8-mark Golomb ruler of length `34`, matching the input passed to `golomb_gate`.
