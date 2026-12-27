# Matrix Diagonal Sum

- **LeetCode Problem:** [1572. Matrix Diagonal Sum](https://leetcode.com/problems/matrix-diagonal-sum/)
- **Difficulty:** Easy
- **Topics:** Array, Matrix

---

## Problem Description

Given a square matrix `mat`, return the sum of the matrix diagonals.

Only include the sum of all the elements on the primary diagonal and all the elements on the secondary diagonal that are not part of the primary diagonal.

### Examples

#### Example 1
**Input:**
```text
mat = [[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]]
```

**Output:**
```text
25
```

**Explanation:** Diagonals sum: `1 + 5 + 9 + 3 + 7 = 25`. Notice that element `mat[1][1] = 5` is counted only once.

#### Example 2
**Input:**
```text
mat = [[1, 1, 1, 1],
       [1, 1, 1, 1],
       [1, 1, 1, 1],
       [1, 1, 1, 1]]
```

**Output:**
```text
8
```

---

## Optimal Solution (Single Loop over Diagonals)

### Idea

For a square `n × n` matrix, every row `i` contributes:
- **Primary diagonal element:** `mat[i][i]`
- **Secondary diagonal element:** `mat[i][n - 1 - i]`

If `n` is **odd**, the center element `mat[n // 2][n // 2]` lies on **both** diagonals and gets added twice — so we subtract it once at the end.

If `n` is **even**, the two diagonals do not overlap, so we return `sum1` directly.

### Python Code

```python
class Solution(object):
    def diagonalSum(self, mat):
        n=len(mat)
        sum1=0
        if n%2!=0:
            for i in range(n):
                sum1=sum1+mat[i][i]
                sum1=sum1+mat[i][n-1-i]
            sum1=sum1-mat[n/2][n/2]
            return sum1
        else:
            for i in range(n):
                sum1=sum1+mat[i][i]
                sum1=sum1+mat[i][n-1-i]
            return sum1
```

*(Note: This runs under LeetCode's Python 2 environment where `n/2` performs integer division. In Python 3, use `n//2`.)*

### Step-by-Step Explanation

#### 1. Initialize Size and Running Sum
```python
n=len(mat)
sum1=0
```
Store the dimension `n` of the square matrix and initialize `sum1 = 0`.

#### 2. Odd Matrix Case (`n % 2 != 0`)
```python
for i in range(n):
    sum1=sum1+mat[i][i]
    sum1=sum1+mat[i][n-1-i]
sum1=sum1-mat[n/2][n/2]
return sum1
```
Add both diagonal elements for every row `i`, then subtract the center element once since it belongs to both diagonals.

#### 3. Even Matrix Case (`n % 2 == 0`)
```python
for i in range(n):
    sum1=sum1+mat[i][i]
    sum1=sum1+mat[i][n-1-i]
return sum1
```
Add both diagonal elements for every row `i` and return `sum1` directly (no overlap).

---

### Dry Run

#### Example 1 (Odd `n = 3`): `mat = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]`

| `i` | Primary `mat[i][i]` | Secondary `mat[i][2-i]` | `sum1` |
| :---: | :---: | :---: | :---: |
| 0 | `mat[0][0] = 1` | `mat[0][2] = 3` | 4 |
| 1 | `mat[1][1] = 5` | `mat[1][1] = 5` | 14 |
| 2 | `mat[2][2] = 9` | `mat[2][0] = 7` | 30 |

- `n` is odd → subtract `mat[1][1] = 5` → `30 - 5 = 25`.
- **Final Output:** `25`

#### Example 2 (Even `n = 4`): `mat = [[1, 1, 1, 1], ...]`
- Each of the `4` rows adds `1 + 1 = 2` → `sum1 = 8`.
- `n` is even → no subtraction needed.
- **Final Output:** `8`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single loop iterating through the `n` rows (no need for nested `O(n²)` traversal).
- **Space Complexity:** `O(1)`
  - Only scalar variables (`n`, `sum1`, `i`) are used.

---

## Key Learnings

- You can access both diagonals of a square matrix in **`O(n)` time** using `mat[i][i]` and `mat[i][n - 1 - i]`.
- Always check whether the primary and secondary diagonals overlap (when `n` is odd, subtract `mat[n // 2][n // 2]` once).
- Remember the difference between integer division in Python 2 (`/`) and Python 3 (`//`).

---

## Conclusion

This solution computes the matrix diagonal sum optimally in **`O(n)` time** and **`O(1)` space** by summing both diagonals in one loop and subtracting the center element when `n` is odd.
