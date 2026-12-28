# Search a 2D Matrix II

- **LeetCode Problem:** [240. Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/)
- **Difficulty:** Medium
- **Topics:** Array, Binary Search, Divide and Conquer, Matrix

---

## Problem Description

Write an efficient algorithm that searches for a value `target` in an `m x n` integer matrix `matrix`. This matrix has the following properties:

- Integers in each row are sorted in ascending from left to right.
- Integers in each column are sorted in ascending from top to bottom.

### Example

#### Example 1
**Input:**
```text
matrix = [[1, 4, 7, 11, 15],
          [2, 5, 8, 12, 19],
          [3, 6, 9, 16, 22],
          [10, 13, 14, 17, 24],
          [18, 21, 23, 26, 30]]
target = 5
```

**Output:**
```text
true
```

---

## Optimal Solution (Staircase Search from Top-Right Corner)

### Idea

Start at the **top-right corner** `(i = 0, j = m - 1)`:

- Every element **to the left** is smaller.
- Every element **below** is larger.

So at each step we can eliminate either an entire **row** or an entire **column**:
- If `matrix[i][j] == target` → found, return `True`.
- If `matrix[i][j] < target` → `target` cannot be in the current row (all elements left are even smaller) → move **down** (`i = i + 1`).
- If `matrix[i][j] > target` → `target` cannot be in the current column (all elements below are even larger) → move **left** (`j = j - 1`).

### Python Code

```python
class Solution(object):
    def searchMatrix(self, matrix, target):
        n=len(matrix)
        m=len(matrix[0])
        i=0
        j=m-1
        while i<n and j>=0:
            if matrix[i][j]==target:
                return True
            elif matrix[i][j]<target:
                i=i+1
            else:
                j=j-1
        return False
```

### Step-by-Step Explanation

#### 1. Initialize Dimensions and Start Position
```python
n=len(matrix)
m=len(matrix[0])
i=0
j=m-1
```
Start at the top-right cell `(0, m - 1)`.

#### 2. Staircase Elimination Loop
```python
while i<n and j>=0:
    if matrix[i][j]==target:
        return True
    elif matrix[i][j]<target:
        i=i+1
    else:
        j=j-1
```
Each iteration either finds `target`, moves one row down, or moves one column left until stepping out of bounds.

#### 3. Target Not Found
```python
return False
```

---

### Dry Run (`target = 5`)

- `n = 5`, `m = 5`, start at `(i = 0, j = 4)`

| Step | `(i, j)` | `matrix[i][j]` | Comparison | Next Move |
| :---: | :---: | :---: | :---: | :--- |
| 1 | `(0, 4)` | 15 | `15 > 5` | Left → `j = 3` |
| 2 | `(0, 3)` | 11 | `11 > 5` | Left → `j = 2` |
| 3 | `(0, 2)` | 7 | `7 > 5` | Left → `j = 1` |
| 4 | `(0, 1)` | 4 | `4 < 5` | Down → `i = 1` |
| 5 | `(1, 1)` | 5 | `5 == 5` | Return `True` |

**Final Output:** `True`

---

### Complexity Analysis

- **Time Complexity:** `O(n + m)`
  - Starting at the top-right corner, `i` can increase at most `n` times and `j` can decrease at most `m` times.
- **Space Complexity:** `O(1)`
  - Only scalar pointer variables (`n`, `m`, `i`, `j`) are used.

---

## Key Learnings

- Choosing the **top-right** (or **bottom-left**) corner gives opposite monotonic directions (smaller left, larger down), enabling linear `O(n + m)` search.
- Starting from top-left or bottom-right does *not* work for elimination because both adjacent directions move the same way (both increase or both decrease).

---

## Conclusion

This **staircase search** solution finds `target` optimally in **`O(n + m)` time** and **`O(1)` space** by eliminating a full row or column at every step.
