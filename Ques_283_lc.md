# Move Zeroes

- **LeetCode Problem:** [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)
- **Difficulty:** Easy
- **Topics:** Array, Two Pointers

---

## Problem Description

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Note** that you must do this in-place without making a copy of the array.

### Examples

#### Example 1
**Input:**
```text
nums = [0, 1, 0, 3, 12]
```

**Output:**
```text
[1, 3, 12, 0, 0]
```

#### Example 2
**Input:**
```text
nums = [0]
```

**Output:**
```text
[0]
```

### Constraints

- `1 <= nums.length <= 10⁴`
- `-2³¹ <= nums[i] <= 2³¹ - 1`

---

## Optimal Solution (Two Pointers — In-Place Swap)

### Idea

Maintain a write pointer `i` that tracks the position where the **next non-zero element** should be placed.

Traverse the array with a read pointer `j`:
- Whenever `nums[j]` is **non-zero**, swap `nums[i]` and `nums[j]`, then increment `i`.
- Whenever `nums[j]` is **`0`**, simply move `j` forward.

This pushes all zeroes to the end **in-place** while preserving the relative order of non-zero elements.

### Python Code

```python
class Solution(object):
    def moveZeroes(self, nums):
        i=0
        n=len(nums)
        for j in range(n):
            if nums[j]!=0:
                nums[i],nums[j]=nums[j],nums[i]
                i=i+1
        return nums
```

### Step-by-Step Explanation

#### 1. Initialize Pointer and Length
```python
i=0
n=len(nums)
```
- `i` marks the next position to place a non-zero element.
- `n` stores the length of `nums`.

#### 2. Traverse Array with `j`
```python
for j in range(n):
    if nums[j]!=0:
        nums[i],nums[j]=nums[j],nums[i]
        i=i+1
```
- When a non-zero element is found at `j`, swap it with `nums[i]`.
- Advance `i` by `1` so the next non-zero element goes right after it.
- All elements before index `i` are guaranteed to be non-zero and in their original relative order; elements from `i` to `j` are all `0`.

#### 3. Return Modified Array
```python
return nums
```
`nums` has been modified in-place with all zeroes shifted to the end.

---

### Dry Run (`nums = [0, 1, 0, 3, 12]`)

| `j` | `nums[j]` | Action | `i` (after) | `nums` (after) |
| :---: | :---: | :--- | :---: | :--- |
| 0 | 0 | Skip (`0`) | 0 | `[0, 1, 0, 3, 12]` |
| 1 | 1 | Swap `nums[0], nums[1]` | 1 | `[1, 0, 0, 3, 12]` |
| 2 | 0 | Skip (`0`) | 1 | `[1, 0, 0, 3, 12]` |
| 3 | 3 | Swap `nums[1], nums[3]` | 2 | `[1, 3, 0, 0, 12]` |
| 4 | 12 | Swap `nums[2], nums[4]` | 3 | `[1, 3, 12, 0, 0]` |

**Final Output:** `[1, 3, 12, 0, 0]`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single pass over `nums` with pointer `j`; each swap is `O(1)`.
- **Space Complexity:** `O(1)`
  - Modification is done completely in-place with only constant extra variables (`i`, `j`, `n`).

---

## Key Learnings

- The **two-pointer (slow/fast)** pattern is ideal for in-place array partitioning while preserving relative order.
- Swapping non-zero elements forward automatically pushes all zeroes to the back in a single pass.
- In Python, `nums[i], nums[j] = nums[j], nums[i]` swaps elements cleanly without a temporary variable.

---

## Conclusion

This two-pointer solution moves all zeroes to the end **in-place** in optimal **`O(n)` time** and **`O(1)` space** while maintaining the relative order of all non-zero elements.
