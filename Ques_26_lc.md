# Remove Duplicates from Sorted Array

- **LeetCode Problem:** [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)
- **Difficulty:** Easy
- **Topics:** Array, Two Pointers

---

## Problem Description

You are given an integer array `nums` sorted in **non-decreasing order**. Let `k` be the number of distinct elements in `nums`.

Your task is to:

- Modify `nums` **in-place** so that its first `k` elements contain each distinct value exactly once, in sorted order.
- Return `k`.

Only the first `k` elements of `nums` are checked. The remaining elements can have any value, and you do not need to change the length of the array.

### Example

#### Example 1
**Input:**
```text
nums = [1, 1, 2]
```

**Output:**
```text
2, nums = [1, 2, _]
```

**Explanation:** Your function should return `k = 2`, with the first two elements of `nums` being `1` and `2` respectively. It does not matter what you leave beyond the returned `k`.

---

## Optimal Solution (Two Pointers — In-Place)

### Idea

Because the array is already **sorted**, duplicate elements are always adjacent to each other.

Use two pointers:
- **`i` (slow pointer):** index of the last unique element placed in `nums`.
- **`j` (fast pointer):** scans through the array from index `1` to `n - 1`.

Whenever `nums[j] != nums[i]`, we have discovered a new unique element — so increment `i` and copy `nums[j]` into `nums[i]`.

At the end, the number of unique elements is **`i + 1`**.

### Python Code

```python
class Solution(object):
    def removeDuplicates(self, nums):
        n=len(nums)
        i=0
        for j in range(1,n):
            if nums[i]!=nums[j]:
                i+=1
                nums[i]=nums[j]
        return i+1
```

### Step-by-Step Explanation

#### 1. Initialize Length and Slow Pointer
```python
n=len(nums)
i=0
```
The first element `nums[0]` is always unique, so `i` starts at `0`.

#### 2. Scan with Fast Pointer `j`
```python
for j in range(1,n):
    if nums[i]!=nums[j]:
        i+=1
        nums[i]=nums[j]
```
- If `nums[j] == nums[i]`, it is a duplicate — skip it.
- If `nums[j] != nums[i]`, it is a new distinct value — advance `i` and overwrite `nums[i]` with `nums[j]`.

#### 3. Return Count of Unique Elements
```python
return i+1
```
Since `i` is a 0-based index of the last unique element, the total count `k` of unique elements is `i + 1`.

---

### Dry Run (`nums = [1, 1, 2]`)

- Initial: `n = 3`, `i = 0`, `nums = [1, 1, 2]`

| `j` | `nums[j]` | `nums[i]` | Condition (`nums[i] != nums[j]`) | `i` (after) | `nums` (after) |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | 1 | False (duplicate, skip) | 0 | `[1, 1, 2]` |
| 2 | 2 | 1 | True (`i += 1`, `nums[1] = 2`) | 1 | `[1, 2, 2]` |

- Return `i + 1 = 1 + 1 = 2`.
- **First `k = 2` elements of `nums`:** `[1, 2]`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single pass through the array with pointer `j`.
- **Space Complexity:** `O(1)`
  - Modification is done completely in-place using only constant extra variables (`n`, `i`, `j`).

---

## Key Learnings

- In a **sorted array**, duplicates are always contiguous, making the two-pointer (slow/fast) technique ideal.
- Overwriting in-place avoids allocating a second array or set, achieving **`O(1)` space**.
- Returning `i + 1` gives the exact count of unique elements placed in `nums[0..i]`.

---

## Conclusion

This two-pointer solution removes duplicates from a sorted array **in-place** in optimal **`O(n)` time** and **`O(1)` space**.
