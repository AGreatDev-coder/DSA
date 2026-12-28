# 01 Matrix

- **LeetCode Problem:** [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
- **Difficulty:** Medium
- **Topics:** Array, Dynamic Programming, Breadth-First Search, Matrix

---

## Problem Description

Given an `m x n` binary matrix `mat`, return *the distance of the nearest `0` for each cell*.

The distance between two cells sharing a common edge is `1`.

### Example

#### Example 1
**Input:**
```text
mat = [[0, 0, 0],
       [0, 1, 0],
       [0, 0, 0]]
```

**Output:**
```text
[[0, 0, 0],
 [0, 1, 0],
 [0, 0, 0]]
```

---

## Optimal Solution (Two-Pass Dynamic Programming — In-Place)

### Idea

The distance from any cell `(i, j)` to the nearest `0` depends on its four neighbors: **top, left, bottom, and right**.

We can solve this cleanly **in-place** in two directional DP passes instead of using a BFS queue:

1. **Initialization:** Replace every `1` with `float('inf')` (leaving every `0` at distance `0`).
2. **Pass 1 (Top-Left → Bottom-Right):** Update each cell using its **top** `(i - 1, j)` and **left** `(i, j - 1)` neighbors.
3. **Pass 2 (Bottom-Right → Top-Left):** Update each cell using its **bottom** `(i + 1, j)` and **right** `(i, j + 1)` neighbors.

Combining both passes guarantees every cell considers the shortest path from all four directions.

### Python Code

```python
class Solution(object):
    def updateMatrix(self, mat):
        row = len(mat)
        col = len(mat[0])

        for i in range(row):
            for j in range(col):
                if mat[i][j]==1:
                    mat[i][j]=float('inf')

        for i in range(row):
            for j in range(col):
                if i>0:
                    mat[i][j] = min(mat[i][j],mat[i-1][j]+1)
                if j>0:
                    mat[i][j] = min(mat[i][j],mat[i][j-1]+1)

        for i in range(row-1,-1,-1):
            for j in range(col-1,-1,-1):
                if i<row-1:
                    mat[i][j] = min(mat[i][j],mat[i+1][j]+1)
                if j<col-1:
                    mat[i][j] = min(mat[i][j],mat[i][j+1]+1)

        return mat
```

### Step-by-Step Explanation

#### 1. Initialize Dimensions and Distances
```python
row = len(mat)
col = len(mat[0])

for i in range(row):
    for j in range(col):
        if mat[i][j]==1:
            mat[i][j]=float('inf')
```
Every `0` already has distance `0`, while every `1` starts as infinity (`float('inf')`) until relaxed by a shorter path.

#### 2. First Pass: Top-Left to Bottom-Right
```python
for i in range(row):
    for j in range(col):
        if i>0:
            mat[i][j] = min(mat[i][j],mat[i-1][j]+1)
        if j>0:
            mat[i][j] = min(mat[i][j],mat[i][j-1]+1)
```
Computes the shortest distance coming from any `0` located **above or to the left**.

#### 3. Second Pass: Bottom-Right to Top-Left
```python
for i in range(row-1,-1,-1):
    for j in range(col-1,-1,-1):
        if i<row-1:
            mat[i][j] = min(mat[i][j],mat[i+1][j]+1)
        if j<col-1:
            mat[i][j] = min(mat[i][j],mat[i][j+1]+1)
```
Refines every cell using the shortest distance coming from any `0` located **below or to the right**.

#### 4. Return Updated Matrix
```python
return mat
```

---

### Dry Run

**Input:** `mat = [[0, 0, 0], [0, 1, 0], [1, 1, 1]]`

**After Initialization:**
```text
[[0,   0,   0],
 [0, inf,   0],
 [inf, inf, inf]]
```

**After Pass 1 (Top-Left → Bottom-Right):**
```text
[[0, 0, 0],
 [0, 1, 0],
 [1, 2, 1]]
```

**After Pass 2 (Bottom-Right → Top-Left):**
```text
[[0, 0, 0],
 [0, 1, 0],
 [1, 2, 1]]
```
*(In this case, distances are already minimal after Pass 1; for matrices with `0`s only at the bottom-right, Pass 2 updates every cell accurately.)*

---

### Complexity Analysis

- **Time Complexity:** `O(m * n)`
  - Three linear scans over the `m × n` matrix (`O(m * n)` each).
- **Space Complexity:** `O(1)` extra space
  - The matrix is updated completely in-place with no BFS queue or auxiliary matrix.

---

## Key Learnings

- Splitting 4-directional grid shortest paths into **two opposite DP passes** avoids a BFS queue and achieves **`O(1)` extra space**.
- Initializing non-zero cells with `float('inf')` ensures `min(...)` relaxation works cleanly.
- Pass 1 propagates distances from top/left, and Pass 2 propagates distances from bottom/right, covering all shortest Manhattan paths (`0 ms` runtime on LeetCode).

---

## Conclusion

This two-pass DP solution computes the nearest-`0` distance for every cell **in-place** in optimal **`O(m * n)` time** and **`O(1)` extra space**.
