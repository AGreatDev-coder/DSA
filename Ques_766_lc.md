# Toeplitz Matrix

- **LeetCode Problem:** [766. Toeplitz Matrix](https://leetcode.com/problems/toeplitz-matrix/)
- **Difficulty:** Easy
- **Topics:** Array, Matrix

---

## Problem Description

Given an `m x n` `matrix`, return `true` if the matrix is Toeplitz. Otherwise, return `false`.

A matrix is **Toeplitz** if every diagonal from top-left to bottom-right has the same elements.

### Example

#### Example 1
**Input:**
```text
matrix = [[1, 2, 3, 4],
          [5, 1, 2, 3],
          [9, 5, 1, 2]]
```

**Output:**
```text
true
```

**Explanation:** In the above grid, the diagonals are: `"[9]"`, `"[5, 5]"`, `"[1, 1, 1]"`, `"[2, 2, 2]"`, `"[3, 3]"`, `"[4]"`. In each diagonal all elements are the same, so the answer is `True`.

---

## Optimal Solution (Compare with Bottom-Right Neighbor)

### Idea

A matrix is Toeplitz if and only if **every cell** equals its **bottom-right diagonal neighbor**:

```text
matrix[i][j] == matrix[i + 1][j + 1]
```

for all `0 <= i < n - 1` and `0 <= j < m - 1`.

If we find even one mismatch, we immediately return `False`. If all pairs match, we return `True`.

### Python Code

```python
class Solution(object):
    def isToeplitzMatrix(self, matrix):
        n=len(matrix)
        m=len(matrix[0])
        for i in range(n-1):
            for j in range (m-1):
                if matrix[i][j]!=matrix[i+1][j+1]:
                    return False
        return True
```

### Step-by-Step Explanation

#### 1. Store Matrix Dimensions
```python
n=len(matrix)
m=len(matrix[0])
```
- `n` is the number of rows.
- `m` is the number of columns.

#### 2. Compare Each Cell with Its Bottom-Right Neighbor
```python
for i in range(n-1):
    for j in range (m-1):
        if matrix[i][j]!=matrix[i+1][j+1]:
            return False
```
Loop only up to `n - 2` and `m - 2` so `i + 1` and `j + 1` stay inside matrix bounds. Return `False` immediately on the first mismatch.

#### 3. Return `True` If All Diagonals Match
```python
return True
```

---

### Dry Run (`matrix = [[1, 2, 3, 4], [5, 1, 2, 3], [9, 5, 1, 2]]`)

- `n = 3`, `m = 4` (loops run `i = 0..1`, `j = 0..2`)

| `(i, j)` | `matrix[i][j]` | `matrix[i+1][j+1]` | Match? |
| :---: | :---: | :---: | :---: |
| `(0, 0)` | 1 | 1 | Yes |
| `(0, 1)` | 2 | 2 | Yes |
| `(0, 2)` | 3 | 3 | Yes |
| `(1, 0)` | 5 | 5 | Yes |
| `(1, 1)` | 1 | 1 | Yes |
| `(1, 2)` | 2 | 2 | Yes |

- All comparisons match → **Final Output:** `True`

---

### Complexity Analysis

- **Time Complexity:** `O(n * m)`
  - Every cell except the last row and last column is checked once.
- **Space Complexity:** `O(1)`
  - Only scalar loop/dimension variables are used.

---

## Key Learnings

- Checking local invariants (`matrix[i][j] == matrix[i + 1][j + 1]`) is enough to verify a global diagonal property.
- Bounding loops to `n - 1` and `m - 1` cleanly prevents out-of-bounds access.
- Early return (`return False`) avoids unnecessary comparisons once a mismatch is found.

---

## Conclusion

This solution verifies whether a matrix is Toeplitz optimally in **`O(n * m)` time** and **`O(1)` space** by comparing each element with its bottom-right neighbor.
