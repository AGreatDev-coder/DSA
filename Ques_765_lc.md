# Couples Holding Hands

- **LeetCode Problem:** [765. Couples Holding Hands](https://leetcode.com/problems/couples-holding-hands/)
- **Difficulty:** Hard
- **Topics:** Greedy, Hash Table (Position Array), Bit Manipulation, Union Find, Graph

---

## Problem Description

There are `n` couples sitting in `2n` seats arranged in a row and want to hold hands.

The people and seats are represented by an integer array `row` where `row[i]` is the ID of the person sitting in the `iᵗʰ` seat. The couples are numbered in order, the first couple being `(0, 1)`, the second couple being `(2, 3)`, and so on with the last couple being `(2n - 2, 2n - 1)`.

Return *the minimum number of swaps so that every couple is sitting side by side*. A swap consists of choosing any two people, then they stand up and switch seats.

### Examples

#### Example 1
**Input:**
```text
row = [0, 2, 1, 3]
```

**Output:**
```text
1
```

**Explanation:** We only need to swap the second (`row[1]`) and third (`row[2]`) person.

#### Example 2
**Input:**
```text
row = [3, 2, 0, 1]
```

**Output:**
```text
0
```

**Explanation:** All couples are already seated side by side.

### Constraints

- `2n == row.length`
- `2 <= n <= 30`
- `0 <= row[i] < 2n`
- All the elements of `row` are **unique**.

---

## Optimal Solution (Greedy + Position Map + XOR Partner Trick)

### Idea

Because couples are paired as `(0, 1), (2, 3), (4, 5), ...`, the partner of any person `x` can be found in `O(1)` using **bitwise XOR with `1`**:

```text
partner = x ^ 1
```
- If `x` is even (e.g., `0` or `2`), `x ^ 1 = x + 1` (`1` or `3`).
- If `x` is odd (e.g., `1` or `3`), `x ^ 1 = x - 1` (`0` or `2`).

We also maintain a position lookup array `pos` where `pos[person] = seat_index` so we can locate any partner in **`O(1)` time**.

Walk through the seats **two at a time** (`i = 0, 2, 4, ...`):
- If `row[i + 1]` is already `row[i]`'s partner, do nothing.
- Otherwise, greedily swap `row[i + 1]` with the person at `pos[partner]`, increment `swaps`, and update `pos` for both swapped people.

### Python Code

```python
class Solution:
    def minSwapsCouples(self, row: list[int]) -> int:
        n = len(row)
        pos = [0] * n
        for i in range(n):
            pos[row[i]] = i

        swaps = 0
        for i in range(0, n, 2):
            partner = row[i] ^ 1
            if row[i + 1] != partner:
                swaps += 1
                partner_idx = pos[partner]
                other_person = row[i + 1]

                row[i + 1], row[partner_idx] = row[partner_idx], row[i + 1]
                pos[other_person] = partner_idx
                pos[partner] = i + 1

        return swaps
```

### Step-by-Step Explanation

#### 1. Build the Position Array
```python
n = len(row)
pos = [0] * n
for i in range(n):
    pos[row[i]] = i
```
Maps each person's ID directly to their current seat index for `O(1)` lookups.

#### 2. Check Each Seat Pair `(i, i + 1)`
```python
swaps = 0
for i in range(0, n, 2):
    partner = row[i] ^ 1
```
Compute the exact partner ID of `row[i]` using `row[i] ^ 1`.

#### 3. Greedily Swap If Mismatched
```python
if row[i + 1] != partner:
    swaps += 1
    partner_idx = pos[partner]
    other_person = row[i + 1]

    row[i + 1], row[partner_idx] = row[partner_idx], row[i + 1]
    pos[other_person] = partner_idx
    pos[partner] = i + 1
```
- Increment `swaps`.
- Find where `partner` is currently sitting (`partner_idx = pos[partner]`).
- Swap `row[i + 1]` and `row[partner_idx]`.
- Update `pos` for both moved people so future lookups stay accurate.

#### 4. Return Minimum Swaps
```python
return swaps
```

---

### Dry Run

#### Example 1: `row = [0, 2, 1, 3]`

- Initial `pos`: `pos[0] = 0`, `pos[1] = 2`, `pos[2] = 1`, `pos[3] = 3` → `pos = [0, 2, 1, 3]`
- `swaps = 0`

| `i` | `row[i]` | `partner = row[i] ^ 1` | `row[i + 1]` | Action | `row` (after) | `swaps` |
| :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| 0 | 0 | 1 | 2 | Swap `row[1]` (`2`) & `row[2]` (`1`), update `pos` | `[0, 1, 2, 3]` | 1 |
| 2 | 2 | 3 | 3 | Already paired, skip | `[0, 1, 2, 3]` | 1 |

- **Final Output:** `1`

#### Example 2: `row = [3, 2, 0, 1]`
- `i = 0`: `partner = 3 ^ 1 = 2` == `row[1]` (`2`) → skip
- `i = 2`: `partner = 0 ^ 1 = 1` == `row[3]` (`1`) → skip
- **Final Output:** `0`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Building `pos` takes `O(n)`.
  - Checking each pair and performing `O(1)` swaps takes `O(n)`.
  - *(Note: here `n = len(row)`, the total number of seats.)*
- **Space Complexity:** `O(n)`
  - The position lookup array `pos` stores `n` indices.

---

## Key Learnings

- **XOR Trick (`x ^ 1`):** Flips the last bit to find the adjacent partner for any `(2k, 2k + 1)` pair in `O(1)`.
- Maintaining an inverse index map (`pos[value] = index`) turns repeated searches from `O(n)` into `O(1)`.
- The greedy strategy is provably optimal here: each swap fixes at least one couple (or two when completing a cycle), minimizing total swaps (`0 ms` runtime on LeetCode).

---

## Conclusion

This greedy solution solves **Couples Holding Hands** optimally in **`O(n)` time** and **`O(n)` space** using the `x ^ 1` partner trick and a live position lookup array.
