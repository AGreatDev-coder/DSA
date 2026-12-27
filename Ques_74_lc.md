# Search a 2D Matrix

- **LeetCode Problem:** [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)
- **Difficulty:** Medium
- **Topics:** Array, Binary Search, Matrix

---

## Problem Description

You are given an `m x n` integer matrix `matrix` with the following two properties:

- Each row is sorted in non-decreasing order.
- The first integer of each row is greater than the last integer of the previous row.

Given an integer `target`, return `true` if `target` is in `matrix` or `false` otherwise.

You must write a solution in `O(log(m * n))` time complexity.

### Example

#### Example 1
**Input:**
```text
matrix = [[1, 3, 5, 7],
          [10, 11, 16, 20],
          [23, 30, 34, 60]]
target = 3
```

**Output:**
```text
true
```

---

## Optimal Solution (Binary Search on Virtual 1D Array)

### Idea

Because every row is sorted and each row starts strictly greater than the previous row's last element, the entire `m × n` matrix behaves like a **single sorted 1D array** of length `m * n`.

We can apply standard **Binary Search** directly over the index range `[0, m * n - 1]` without flattening the matrix, by converting any 1D index `mid` into 2D coordinates:

```text
row = mid // n
col = mid % n
```

### Python Code

```python
class Solution(object):
    def searchMatrix(self, matrix, target):
        m = len(matrix)
        n = len(matrix[0])

        start = 0
        end = m * n - 1

        while start <= end:
            mid = (start + end) // 2

            row = mid // n
            col = mid % n

            if matrix[row][col] == target:
                return True

            elif matrix[row][col] < target:
                start = mid + 1

            else:
                end = mid - 1

        return False
```

### Step-by-Step Explanation

#### 1. Initialize Dimensions and Search Bounds
```python
m = len(matrix)
n = len(matrix[0])

start = 0
end = m * n - 1
```
- `m` is the number of rows, `n` is the number of columns.
- `start` and `end` cover all `m * n` elements as if they were laid out in a 1D sorted array.

#### 2. Binary Search Loop and 1D → 2D Mapping
```python
while start <= end:
    mid = (start + end) // 2

    row = mid // n
    col = mid % n
```
- Compute the middle index `mid`.
- Map `mid` to its corresponding matrix cell `(row, col)` using integer division and modulo by the number of columns `n`.

#### 3. Compare with Target
```python
if matrix[row][col] == target:
    return True

elif matrix[row][col] < target:
    start = mid + 1

else:
    end = mid - 1
```
- If equal, return `True`.
- If smaller than `target`, discard the left half (`start = mid + 1`).
- If larger than `target`, discard the right half (`end = mid - 1`).

#### 4. Target Not Found
```python
return False
```
If the search range empties without finding `target`, return `False`.

---

### Dry Run

**Input:** `matrix = [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]]`, `target = 3`
- `m = 3`, `n = 4`, `start = 0`, `end = 11`

| Iteration | `start` | `end` | `mid` | `(row, col)` | `matrix[row][col]` | Action |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 0 | 11 | 5 | `(1, 1)` | 11 | `11 > 3` → `end = 4` |
| 2 | 0 | 4 | 2 | `(0, 2)` | 5 | `5 > 3` → `end = 1` |
| 3 | 0 | 1 | 0 | `(0, 0)` | 1 | `1 < 3` → `start = 1` |
| 4 | 1 | 1 | 1 | `(0, 1)` | 3 | `3 == 3` → return `True` |

**Final Output:** `True`

---

### Complexity Analysis

- **Time Complexity:** `O(log(m * n))`
  - Standard binary search halves the `m * n` search space on every iteration.
- **Space Complexity:** `O(1)`
  - No flattening or extra data structure is created; only scalar variables are used.

---

## Key Learnings

- Any row-wise and cross-row sorted `m × n` matrix can be treated as a virtual sorted 1D array of size `m * n`.
- The index conversion formula **`row = mid // n`** and **`col = mid % n`** (using the column count `n`) avoids extra memory completely.
- Achieves optimal **`O(log(m * n))` time** and **`O(1)` space** (`0 ms` runtime on LeetCode).

---

## Conclusion

This solution searches a sorted 2D matrix optimally in **`O(log(m * n))` time** and **`O(1)` space** by applying binary search directly over a virtual 1D index range.
