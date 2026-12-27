# Max Consecutive Ones

- **LeetCode Problem:** [485. Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/)
- **Difficulty:** Easy
- **Topics:** Array

---

## Problem Description

Given a binary array `nums`, return *the maximum number of consecutive `1`'s in the array*.

### Examples

#### Example 1
**Input:**
```text
nums = [1, 1, 0, 1, 1, 1]
```

**Output:**
```text
3
```

**Explanation:** The first two digits or the last three digits are consecutive `1`s. The maximum number of consecutive `1`s is `3`.

#### Example 2
**Input:**
```text
nums = [1, 0, 1, 1, 0, 1]
```

**Output:**
```text
2
```

### Constraints

- `1 <= nums.length <= 10⁵`
- `nums[i]` is either `0` or `1`.

---

## Optimal Solution (Single Pass Streak Counter)

### Idea

Keep track of two counters while scanning the array once:

- `temp_count`: the length of the **current** streak of consecutive `1`s.
- `count`: the **maximum** streak length seen so far.

Whenever we see a `1`, increment `temp_count`. Whenever we see a `0`, update `count = max(count, temp_count)` and reset `temp_count` to `0`.

At the end, return `max(count, temp_count)` so a streak ending at the last element is also counted.

### Python Code

```python
class Solution(object):
    def findMaxConsecutiveOnes(self, nums):
        temp_count = 0
        count = 0
        for i in range (len(nums)):
            if nums[i]==1:
                temp_count+=1
            else:
                count = max(count,temp_count)
                temp_count=0
        return max(count,temp_count)
```

### Step-by-Step Explanation

#### 1. Initialize Counters
```python
temp_count = 0
count = 0
```
- `temp_count` tracks the ongoing streak of `1`s.
- `count` stores the best streak found so far.

#### 2. Traverse Array
```python
for i in range (len(nums)):
    if nums[i]==1:
        temp_count+=1
    else:
        count = max(count,temp_count)
        temp_count=0
```
- If `nums[i]` is `1`, extend the current streak (`temp_count += 1`).
- If `nums[i]` is `0`, compare the finished streak with `count` and reset `temp_count = 0`.

#### 3. Handle Trailing Streak and Return
```python
return max(count,temp_count)
```
Ensures that if the array ends with `1`s (without a trailing `0`), the final streak is included in the maximum.

---

### Dry Run (`nums = [1, 1, 0, 1, 1, 1]`)

| `i` | `nums[i]` | Action | `temp_count` | `count` |
| :---: | :---: | :--- | :---: | :---: |
| 0 | 1 | Increment `temp_count` | 1 | 0 |
| 1 | 1 | Increment `temp_count` | 2 | 0 |
| 2 | 0 | Update `count`, reset `temp_count` | 0 | 2 |
| 3 | 1 | Increment `temp_count` | 1 | 2 |
| 4 | 1 | Increment `temp_count` | 2 | 2 |
| 5 | 1 | Increment `temp_count` | 3 | 2 |

- Return `max(count, temp_count) = max(2, 3) = 3`.
- **Final Output:** `3`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single pass through the array `nums`.
- **Space Complexity:** `O(1)`
  - Only two integer counters (`temp_count` and `count`) are used.

---

## Key Learnings

- Maintaining a running streak (`temp_count`) and global maximum (`count`) solves consecutive-element problems in a single pass.
- Always check `max(count, temp_count)` after the loop ends so you don't miss a streak ending at the last index.

---

## Conclusion

This solution finds the maximum number of consecutive `1`s optimally in **`O(n)` time** and **`O(1)` space** with a single pass over the array.
