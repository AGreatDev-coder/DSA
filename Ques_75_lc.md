# Sort Colors

- **LeetCode Problem:** [75. Sort Colors](https://leetcode.com/problems/sort-colors/)
- **Difficulty:** Medium
- **Topics:** Array, Two Pointers, Sorting

---

## Problem Description

You are given an array `nums` with `n` objects colored red, white, or blue, sort them **in-place** so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers `0`, `1`, and `2` to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.

### Examples

#### Example 1
**Input:**
```text
nums = [2, 0, 2, 1, 1, 0]
```

**Output:**
```text
[0, 0, 1, 1, 2, 2]
```

**Explanation:** The array has two `0`s, two `1`s, and two `2`s. Sorting them in-place places all `0`s first, then all `1`s, then all `2`s.

#### Example 2
**Input:**
```text
nums = [2, 0, 1]
```

**Output:**
```text
[0, 1, 2]
```

**Explanation:** The array has one each of `0`, `1`, and `2`, arranged in-place in the order `0, 1, 2`.

### Constraints

- `n == nums.length`

---

## Solution (Counting Sort — In-Place Overwrite)

### Idea

Since `nums` contains only three distinct values (`0`, `1`, and `2`), we can count how many times each value appears and then overwrite `nums` in-place with all `0`s first, followed by all `1`s, and finally all `2`s.

### Python Code

```python
class Solution:
    def sortColors(self, nums):
        count0 = nums.count(0)
        count1 = nums.count(1)
        count2 = nums.count(2)

        for i in range(count0):
            nums[i] = 0

        for i in range(count0, count0 + count1):
            nums[i] = 1

        for i in range(count0 + count1, len(nums)):
            nums[i] = 2
```

### Step-by-Step Explanation

#### 1. Count Occurrences of `0`, `1`, and `2`
```python
count0 = nums.count(0)
count1 = nums.count(1)
count2 = nums.count(2)
```
Count how many `0`s, `1`s, and `2`s are present in `nums`.

#### 2. Fill in `0`s
```python
for i in range(count0):
    nums[i] = 0
```
Set indices `[0, count0 - 1]` to `0`.

#### 3. Fill in `1`s
```python
for i in range(count0, count0 + count1):
    nums[i] = 1
```
Set indices `[count0, count0 + count1 - 1]` to `1`.

#### 4. Fill in `2`s
```python
for i in range(count0 + count1, len(nums)):
    nums[i] = 2
```
Set indices `[count0 + count1, len(nums) - 1]` to `2`.

---

### Dry Run (`nums = [2, 0, 2, 1, 1, 0]`)

- `count0 = 2`, `count1 = 2`, `count2 = 2`, `len(nums) = 6`
- Fill `0`s at indices `0..1`: `[0, 0, 2, 1, 1, 0]`
- Fill `1`s at indices `2..3`: `[0, 0, 1, 1, 1, 0]`
- Fill `2`s at indices `4..5`: `[0, 0, 1, 1, 2, 2]`

**Final Output:** `[0, 0, 1, 1, 2, 2]`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Counting occurrences scans `nums` linearly, and the three overwrite loops together touch each index exactly once.
- **Space Complexity:** `O(1)`
  - Modification is done completely in-place with only a constant number of counters (`count0`, `count1`, `count2`).

---

## Key Learnings

- When the value domain is small and fixed (`{0, 1, 2}`), **counting sort** sorts in-place in **`O(n)` time** and **`O(1)` space** without using the library sort.
- Partitioning index ranges cleanly avoids creating any auxiliary array.

---

## Conclusion

This counting-sort solution sorts `nums` **in-place** in **`O(n)` time** and **`O(1)` space** without relying on built-in sorting functions.
