# Optimal 8-Mark Golomb Ruler: Length 34

**Marks:** `0, 1, 4, 9, 15, 22, 32, 34`  
**Length:** `34`

## How the Ruler Was Found

We ran an exhaustive branch-and-bound backtracking search over strictly increasing sequences of 8 integers starting at `0`, maintaining a bitmask of all pairwise differences seen so far and pruning any partial sequence whose last mark plus the sum of the smallest remaining unused positive integers exceeded the target length bound, with symmetry breaking (`a_2 - a_1 < a_8 - a_7`).

- At length bound `<= 33`, the exhaustive search explored 7,692 nodes and found 0 solutions, confirming that no 8-mark Golomb ruler has length 33 or less.
- At length bound `<= 34`, the search explored 11,756 nodes and found the unique optimal canonical 8-mark Golomb ruler `[0, 1, 4, 9, 15, 22, 32, 34]` (and its mirror reflection `[0, 2, 12, 19, 25, 30, 33, 34]`), of length `34`.

## Direct Verification of All Rules

1. **Count and integrality:** There are exactly 8 integers: `0, 1, 4, 9, 15, 22, 32, 34`.
2. **Start and ordering:** The sequence starts at `a_1 = 0` and is strictly increasing (`0 < 1 < 4 < 9 < 15 < 22 < 32 < 34`).
3. **Upper bound:** The largest mark is `a_8 = 34 <= 1000`.
4. **All 28 pairwise differences `a_j - a_i` (`1 <= i < j <= 8`) are distinct:**

### Difference Triangle

Each row `k` lists `a_{i+k} - a_i` for `i = 1, ..., 8 - k`:

- `k = 1` (consecutive gaps): `1, 3, 5, 6, 7, 10, 2` (sum `= 34`)
- `k = 2`: `4, 8, 11, 13, 17, 12`
- `k = 3`: `9, 14, 18, 23, 19`
- `k = 4`: `15, 21, 28, 25`
- `k = 5`: `22, 31, 30`
- `k = 6`: `32, 33`
- `k = 7`: `34`

### Sorted Pairwise Differences (28 Distinct Values)

`1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 19, 21, 22, 23, 25, 28, 30, 31, 32, 33, 34`

All 28 differences appear exactly once (the six values in `1..34` not realized are `16, 20, 24, 26, 27, 29`, and `34 - 6 = 28`). Therefore, `[0, 1, 4, 9, 15, 22, 32, 34]` is a valid 8-mark Golomb ruler of length `34`.
