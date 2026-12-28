# Set Matrix Zeroes

- **LeetCode Problem:** [73. Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)
- **Difficulty:** Medium
- **Topics:** Array, Hash Table, Matrix

---

## Problem Description

Given an `m x n` integer matrix `matrix`, if an element is `0`, set its entire row and column to `0`'s.

You must do it **in place**.

### Examples

#### Example 1
**Input:**
```text
matrix = [[1, 1, 1],
          [1, 0, 1],
          [1, 1, 1]]
```

**Output:**
```text
[[1, 0, 1],
 [0, 0, 0],
 [1, 0, 1]]
```

#### Example 2
**Input:**
```text
matrix = [[0, 1, 2, 0],
          [3, 4, 5, 2],
          [1, 3, 1, 5]]
```

**Output:**
```text
[[0, 0, 0, 0],
 [0, 4, 5, 0],
 [0, 3, 1, 0]]
```

---

## Optimal Solution (First Row & First Column as Markers — `O(1)` Space)

### Idea

Instead of allocating extra arrays to track which rows and columns contain `0`, reuse the **first row (`matrix[0][j]`)** and **first column (`matrix[i][0]`)** of the matrix itself as in-place markers.

1. First, record two booleans:
   - `first_row`: whether the original first row contains a `0`.
   - `first_col`: whether the original first column contains a `0`.
2. Scan the submatrix `(1..row-1, 1..col-1)`. Whenever `matrix[i][j] == 0`, mark `matrix[i][0] = 0` and `matrix[0][j] = 0`.
3. Zero out every inner row `i >= 1` where `matrix[i][0] == 0`.
4. Zero out every inner column `j >= 1` where `matrix[0][j] == 0`.
5. Finally, if `first_row` is `True`, zero out row `0`; if `first_col` is `True`, zero out column `0`.

### Python Code

```python
class Solution(object):
    def setZeroes(self, matrix):
        row = len(matrix)
        col = len(matrix[0])

        first_row = any(matrix[0][j] == 0 for j in range(col))
        first_col = any(matrix[i][0] == 0 for i in range(row))

        for i in range(1, row):
            for j in range(1, col):
                if matrix[i][j] == 0:
                    matrix[i][0] = 0
                    matrix[0][j] = 0

        for i in range(1, row):
            if matrix[i][0] == 0:
                for j in range(1, col):
                    matrix[i][j] = 0

        for j in range(1, col):
            if matrix[0][j] == 0:
                for i in range(1, row):
                    matrix[i][j] = 0

        if first_row:
            for j in range(col):
                matrix[0][j] = 0

        if first_col:
            for i in range(row):
                matrix[i][0] = 0
```

### Step-by-Step Explanation

#### 1. Record Original First Row & First Column Status
```python
row = len(matrix)
col = len(matrix[0])

first_row = any(matrix[0][j] == 0 for j in range(col))
first_col = any(matrix[i][0] == 0 for i in range(row))
```
Because we will overwrite cells in row `0` and column `0` as markers, we save whether they originally contained any `0`.

#### 2. Mark Zero Rows & Columns Using Row `0` and Col `0`
```python
for i in range(1, row):
    for j in range(1, col):
        if matrix[i][j] == 0:
            matrix[i][0] = 0
            matrix[0][j] = 0
```
Whenever an inner cell `(i, j)` is `0`, flag its row header `matrix[i][0]` and column header `matrix[0][j]` as `0`.

#### 3. Zero Out Marked Inner Rows
```python
for i in range(1, row):
    if matrix[i][0] == 0:
        for j in range(1, col):
            matrix[i][j] = 0
```

#### 4. Zero Out Marked Inner Columns
```python
for j in range(1, col):
    if matrix[0][j] == 0:
        for i in range(1, row):
            matrix[i][j] = 0
```

#### 5. Zero Out First Row & First Column (If Needed)
```python
if first_row:
    for j in range(col):
        matrix[0][j] = 0

if first_col:
    for i in range(row):
        matrix[i][0] = 0
```
Apply the saved flags last so marker values aren't destroyed before processing the inner matrix.

---

### Dry Run (`matrix = [[1, 1, 1], [1, 0, 1], [1, 1, 1]]`)

- `row = 3`, `col = 3`
- `first_row = False`, `first_col = False`
- Marking pass: `matrix[1][1] == 0` → sets `matrix[1][0] = 0` and `matrix[0][1] = 0`:
  ```text
  [[1, 0, 1],
   [0, 0, 1],
   [1, 1, 1]]
  ```
- Zero marked inner rows (`i = 1`):
  ```text
  [[1, 0, 1],
   [0, 0, 0],
   [1, 1, 1]]
  ```
- Zero marked inner columns (`j = 1`):
  ```text
  [[1, 0, 1],
   [0, 0, 0],
   [1, 0, 1]]
  ```
- `first_row` and `first_col` are `False`, so row `0` and col `0` stay as is.
- **Final Output:** `[[1, 0, 1], [0, 0, 0], [1, 0, 1]]`

---

### Complexity Analysis

- **Time Complexity:** `O(m * n)`
  - Scanning and updating rows/columns touch each cell a constant number of times.
- **Space Complexity:** `O(1)`
  - Only two booleans (`first_row`, `first_col`) and loop variables are used; the matrix's own first row and column serve as markers.

---

## Key Learnings

- Reusing the **first row and first column** as in-place markers eliminates `O(m + n)` auxiliary space.
- Saving `first_row` and `first_col` booleans beforehand prevents marker updates from corrupting the original state of row `0` and column `0`.
- Always update the inner submatrix first and apply `first_row` / `first_col` zeroing at the very end.

---

## Conclusion

This optimal solution modifies the matrix **in-place** in **`O(m * n)` time** and **`O(1)` extra space** by reusing the first row and column as markers.
