# Rotate Array

- **LeetCode Problem:** [189. Rotate Array](https://leetcode.com/problems/rotate-array/)
- **Difficulty:** Medium
- **Topics:** Array, Math, Two Pointers

---

## Problem Description

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative.

### Examples

#### Example 1
**Input:**
```text
nums = [1, 2, 3, 4, 5, 6, 7], k = 3
```

**Output:**
```text
[5, 6, 7, 1, 2, 3, 4]
```

**Explanation:**
- Rotate 1 step to the right: `[7, 1, 2, 3, 4, 5, 6]`
- Rotate 2 steps to the right: `[6, 7, 1, 2, 3, 4, 5]`
- Rotate 3 steps to the right: `[5, 6, 7, 1, 2, 3, 4]`

#### Example 2
**Input:**
```text
nums = [-1, -100, 3, 99], k = 2
```

**Output:**
```text
[3, 99, -1, -100]
```

**Explanation:**
- Rotate 1 step to the right: `[99, -1, -100, 3]`
- Rotate 2 steps to the right: `[3, 99, -1, -100]`

### Constraints

- `1 <= nums.length <= 10⁵`
- `-2³¹ <= nums[i] <= 2³¹ - 1`
- `0 <= k <= 10⁵`

---

## Solution (Three-Reversal Technique)

### Idea

Rotating an array of length `n` to the right by `k` steps can be done cleanly in **three reversals**:

1. Normalize `k = k % n` (since rotating by `n` steps brings the array back to its original order).
2. **Reverse the entire array** — this moves the last `k` elements to the front (in reversed order).
3. **Reverse the first `k` elements** — restores their original order.
4. **Reverse the remaining `n - k` elements** — restores their original order.

### Python Code

```python
class Solution(object):
    def rotate(self, nums, k):
        n = len(nums)
        k = k % n

        nums.reverse()
        nums[:k] = reversed(nums[:k])
        nums[k:] = reversed(nums[k:])
```

### Step-by-Step Explanation

#### 1. Normalize `k`
```python
n = len(nums)
k = k % n
```
Handles cases where `k >= n` so we only perform the effective number of rotations.

#### 2. Reverse the Entire Array
```python
nums.reverse()
```
Reverses `nums` in-place so the last `k` elements move to indices `0..k-1`.

#### 3. Reverse the First `k` Elements
```python
nums[:k] = reversed(nums[:k])
```
Restores the relative order of the first `k` elements (which were originally the last `k`).

#### 4. Reverse the Remaining Elements
```python
nums[k:] = reversed(nums[k:])
```
Restores the relative order of the remaining `n - k` elements (which were originally the first `n - k`).

---

### Dry Run (`nums = [1, 2, 3, 4, 5, 6, 7], k = 3`)

- `n = 7`, `k = 3 % 7 = 3`

| Step | Operation | `nums` |
| :---: | :--- | :--- |
| Initial | Original array | `[1, 2, 3, 4, 5, 6, 7]` |
| 1 | `nums.reverse()` | `[7, 6, 5, 4, 3, 2, 1]` |
| 2 | `nums[:3] = reversed(nums[:3])` | `[5, 6, 7, 4, 3, 2, 1]` |
| 3 | `nums[3:] = reversed(nums[3:])` | `[5, 6, 7, 1, 2, 3, 4]` |

**Final Output:** `[5, 6, 7, 1, 2, 3, 4]`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Each reversal visits elements linearly: `O(n) + O(k) + O(n - k) = O(n)`.
- **Space Complexity:** `O(n)` (slice copies)
  - `nums.reverse()` is in-place (`O(1)`), while Python slicing (`nums[:k]`, `nums[k:]`) allocates temporary sublists totaling `O(n)` extra space. Using a manual two-pointer swap helper function achieves strict `O(1)` extra space.

---

## Key Learnings

- Always take `k = k % n` before rotating so `k > n` is handled properly.
- The **three-reversal trick** is one of the cleanest ways to rotate an array in linear time (`0 ms` runtime on LeetCode).
- Be mindful that Python slice assignment (`nums[:k]`) creates temporary copies under the hood, unlike two-pointer in-place reversal.

---

## Conclusion

This solution rotates the array right by `k` steps cleanly in **`O(n)` time** using the three-reversal technique (`0 ms` runtime on LeetCode).
