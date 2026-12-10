# Optimal 8-mark Golomb ruler: length 34

Marks: `0, 2, 12, 19, 25, 30, 33, 34`

Consecutive gaps: `2, 10, 7, 6, 5, 3, 1` (sum `2 + 10 + 7 + 6 + 5 + 3 + 1 = 34`).

## Search method

We ran an exhaustive branch-and-bound backtracking search over strictly increasing sequences of 8 integers `0 = a_1 < a_2 < ... < a_8 <= L`. At each partial ruler of depth `k` with last mark `last` and bitmask `mask` of already-used pairwise differences, the remaining `r = 8 - k` consecutive gaps must be `r` distinct positive integers absent from `mask`; therefore the sum of the `r` smallest unused positive integers is an admissible lower bound on `a_8 - last`.

- For `L = 33`, the exhaustive search explored `7,692` nodes and found `0` solutions, confirming no 8-mark Golomb ruler of length `33` or less exists.
- For `L = 34`, the exhaustive search explored `11,756` nodes and found exactly `2` ordered solutions, which are mirror reflections of each other: `[0, 1, 4, 9, 15, 22, 32, 34]` and `[0, 2, 12, 19, 25, 30, 33, 34]`.

This submission presents the ruler `[0, 2, 12, 19, 25, 30, 33, 34]`.

## Direct verification against `rules.md`

1. **Count and types:** Exactly 8 integers (`0, 2, 12, 19, 25, 30, 33, 34`).
2. **Start and ordering:** Starts at `a_1 = 0` and is strictly increasing (`0 < 2 < 12 < 19 < 25 < 30 < 33 < 34`).
3. **Bound and length:** Every mark is at most `1000`, and the largest mark is `a_8 = 34`.
4. **All 28 pairwise differences `a_j - a_i` (`1 <= i < j <= 8`):**

| `a_i` | `a_j` | `a_j - a_i` | `a_i` | `a_j` | `a_j - a_i` |
|---:|---:|---:|---:|---:|---:|
| 0 | 2 | 2 | 12 | 25 | 13 |
| 0 | 12 | 12 | 12 | 30 | 18 |
| 0 | 19 | 19 | 12 | 33 | 21 |
| 0 | 25 | 25 | 12 | 34 | 22 |
| 0 | 30 | 30 | 19 | 25 | 6 |
| 0 | 33 | 33 | 19 | 30 | 11 |
| 0 | 34 | 34 | 19 | 33 | 14 |
| 2 | 12 | 10 | 19 | 34 | 15 |
| 2 | 19 | 17 | 25 | 30 | 5 |
| 2 | 25 | 23 | 25 | 33 | 8 |
| 2 | 30 | 28 | 25 | 34 | 9 |
| 2 | 33 | 31 | 30 | 33 | 3 |
| 2 | 34 | 32 | 30 | 34 | 4 |
| 12 | 19 | 7 | 33 | 34 | 1 |

Sorted differences (28 distinct integers in `1..34`):
`1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 21, 22, 23, 25, 28, 30, 31, 32, 33, 34`.

Missing integers in `1..34` (6 values): `16, 20, 24, 26, 27, 29`.

Since `28 + 6 = 34` and every integer in `1..34` appears either once in the sorted difference list or once in the missing list, all 28 pairwise differences are distinct. Therefore `0, 2, 12, 19, 25, 30, 33, 34` is a valid 8-mark Golomb ruler of length `34`.
