# 8-Mark Golomb Ruler of Length 34

Marks: `0, 1, 4, 9, 15, 22, 32, 34`

Length: `34`

## How These Marks Were Found

We searched for an 8-mark Golomb ruler `0 = a_1 < a_2 < ... < a_8 = L` by increasing the target length `L` from `28` (since there are `C(8, 2) = 28` pairwise differences) using depth-first backtracking with bitmask tracking of all used differences `a_j - a_i` (`1 <= i < j <= 8`). The first length at which the search returned a valid ruler was `L = 34`, producing `[0, 1, 4, 9, 15, 22, 32, 34]`.

## Verification of All Conditions

1. **Count and domain:** There are exactly 8 integers: `0, 1, 4, 9, 15, 22, 32, 34`.
2. **Start, order, and upper bound:** `a_1 = 0`, `0 < 1 < 4 < 9 < 15 < 22 < 32 < 34 <= 1000`.
3. **Length:** The largest mark is `a_8 = 34`.
4. **All 28 pairwise differences `a_j - a_i` (`i < j`) are strictly distinct:**

### Pairwise Difference Table (`a_j - a_i`)

| `a_i \ a_j` | `1` | `4` | `9` | `15` | `22` | `32` | `34` |
|---:|---:|---:|---:|---:|---:|---:|---:|
| **`0`** | 1 | 4 | 9 | 15 | 22 | 32 | 34 |
| **`1`** | — | 3 | 8 | 14 | 21 | 31 | 33 |
| **`4`** | — | — | 5 | 11 | 18 | 28 | 30 |
| **`9`** | — | — | — | 6 | 13 | 23 | 25 |
| **`15`** | — | — | — | — | 7 | 17 | 19 |
| **`22`** | — | — | — | — | — | 10 | 12 |
| **`32`** | — | — | — | — | — | — | 2 |

### Sorted List of All 28 Differences

- `1 = 1 - 0`, `2 = 34 - 32`, `3 = 4 - 1`, `4 = 4 - 0`, `5 = 9 - 4`, `6 = 15 - 9`, `7 = 22 - 15`
- `8 = 9 - 1`, `9 = 9 - 0`, `10 = 32 - 22`, `11 = 15 - 4`, `12 = 34 - 22`, `13 = 22 - 9`, `14 = 15 - 1`
- `15 = 15 - 0`, `17 = 32 - 15`, `18 = 22 - 4`, `19 = 34 - 15`, `21 = 22 - 1`, `22 = 22 - 0`, `23 = 32 - 9`
- `25 = 34 - 9`, `28 = 32 - 4`, `30 = 34 - 4`, `31 = 32 - 1`, `32 = 32 - 0`, `33 = 34 - 1`, `34 = 34 - 0`

Every integer in `{1, 2, ..., 34} \ {16, 20, 24, 26, 27, 29}` appears exactly once (28 distinct values out of 34). Thus `[0, 1, 4, 9, 15, 22, 32, 34]` is a valid 8-mark Golomb ruler of length 34.
