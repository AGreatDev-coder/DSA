# Rotate Image

- **LeetCode Problem:** [48. Rotate Image](https://leetcode.com/problems/rotate-image/)
- **Difficulty:** Medium
- **Topics:** Array, Math, Matrix

---

## Problem Description

You are given an `n x n` 2D `matrix` representing an image, rotate the image by **90** degrees (clockwise).

You have to rotate the image **in-place**, which means you have to modify the input 2D matrix directly. **DO NOT** allocate another 2D matrix and do the rotation.

### Example

#### Example 1
**Input:**
```text
matrix = [[1, 2, 3],
          [4, 5, 6],
          [7, 8, 9]]
```

**Output:**
```text
[[7, 4, 1],
 [8, 5, 2],
 [9, 6, 3]]
```

---

## Optimal Solution (Reverse Rows + Transpose — In-Place)

### Idea

Rotating an `n × n` matrix **90° clockwise** is equivalent to two simple in-place operations:

1. **Reverse the order of rows** (flip vertically: swap row `start` with row `end`).
2. **Transpose the matrix** (swap `matrix[i][j]` with `matrix[j][i]` for `j > i`).

Both steps modify `matrix` directly with **`O(1)` extra space**.

### Python Code

```python
class Solution(object):
    def rotate(self, matrix):
        start=0
        end=len(matrix)-1
        while start<end:
            matrix[start],matrix[end]=matrix[end],matrix[start]
            start+=1
            end-=1

        n=len(matrix)
        for i in range(n):
            for j in range(i+1,n):
                matrix[i][j],matrix[j][i]=matrix[j][i],matrix[i][j]
        return matrix
```

### Step-by-Step Explanation

#### 1. Flip Matrix Vertically (Reverse Rows)
```python
start=0
end=len(matrix)-1
while start<end:
    matrix[start],matrix[end]=matrix[end],matrix[start]
    start+=1
    end-=1
```
Uses two pointers (`start` and `end`) to swap top and bottom rows moving toward the center.

#### 2. Transpose In-Place
```python
n=len(matrix)
for i in range(n):
    for j in range(i+1,n):
        matrix[i][j],matrix[j][i]=matrix[j][i],matrix[i][j]
```
Loops only over the **upper triangle** (`j` starts at `i + 1`) so each off-diagonal pair is swapped exactly once.

#### 3. Return Matrix
```python
return matrix
```

---

### Dry Run (`matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]`)

**Step 1: Reverse rows** (`swap row 0 and row 2`)
```text
[[7, 8, 9],
 [4, 5, 6],
 [1, 2, 3]]
```

**Step 2: Transpose** (swap `(0,1)↔(1,0)`, `(0,2)↔(2,0)`, `(1,2)↔(2,1)`)
```text
[[7, 4, 1],
 [8, 5, 2],
 [9, 6, 3]]
```

**Final Output:** `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]`

---

### Complexity Analysis

- **Time Complexity:** `O(n²)`
  - Reversing rows takes `O(n)` pointer swaps.
  - Transposing swaps all upper-triangular pairs: `n(n - 1) / 2 = O(n²)`.
- **Space Complexity:** `O(1)`
  - All swaps happen directly in-place with no extra matrix allocated.

---

## Key Learnings

- **90° clockwise rotation = vertical flip (reverse rows) + transpose**.
- Starting the inner transpose loop at `j = i + 1` prevents swapping the same pair twice (which would undo the transpose).
- Swapping row references with `matrix[start], matrix[end] = matrix[end], matrix[start]` is clean and `O(1)` extra space in Python.

---

## Conclusion

This solution rotates an `n × n` image **90° clockwise in-place** in optimal **`O(n²)` time** and **`O(1)` extra space** by reversing rows and then transposing the matrix.
