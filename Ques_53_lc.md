# Maximum Subarray

- **LeetCode Problem:** [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)
- **Difficulty:** Medium
- **Topics:** Array, Divide and Conquer, Dynamic Programming (Kadane's Algorithm)

---

## Problem Description

Given an integer array `nums`, find the **subarray** with the largest sum, and return *its sum*.

### Examples

#### Example 1
**Input:**
```text
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

**Output:**
```text
6
```

**Explanation:** The subarray `[4, -1, 2, 1]` has the largest sum `6`.

#### Example 2
**Input:**
```text
nums = [1]
```

**Output:**
```text
1
```

**Explanation:** The subarray `[1]` has the largest sum `1`.

#### Example 3
**Input:**
```text
nums = [5, 4, -1, 7, 8]
```

**Output:**
```text
23
```

**Explanation:** The subarray `[5, 4, -1, 7, 8]` has the largest sum `23`.

### Constraints

- `1 <= nums.length <= 10⁵`
- `-10⁴ <= nums[i] <= 10⁴`

---

## Optimal Solution (Kadane's Algorithm)

### Idea

At each element `nums[i]`, we have two choices:

1. **Start a new subarray** at `nums[i]`.
2. **Extend the previous subarray** ending at `i - 1` (`current_sum + nums[i]`).

So the best subarray ending at index `i` is:

```text
current_sum = max(nums[i], current_sum + nums[i])
```

We update the global best `max_sum = max(max_sum, current_sum)` at every step.

### Python Code

```python
class Solution(object):
    def maxSubArray(self, nums):
        current_sum = nums[0]
        max_sum = nums[0]

        for i in range(1, len(nums)):
            current_sum = max(nums[i], current_sum + nums[i])

            max_sum = max(max_sum, current_sum)

        return max_sum
```

### Step-by-Step Explanation

#### 1. Initialize Running and Global Maximums
```python
current_sum = nums[0]
max_sum = nums[0]
```
Initializing both with `nums[0]` correctly handles arrays where all numbers are negative as well as single-element arrays.

#### 2. Traverse from Index `1` to End
```python
for i in range(1, len(nums)):
    current_sum = max(nums[i], current_sum + nums[i])

    max_sum = max(max_sum, current_sum)
```
- If `current_sum` becomes worse than starting fresh at `nums[i]`, reset `current_sum` to `nums[i]`.
- Update `max_sum` whenever `current_sum` achieves a larger sum.

#### 3. Return Maximum Subarray Sum
```python
return max_sum
```

---

### Dry Run (`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`)

- Initial: `current_sum = -2`, `max_sum = -2`

| `i` | `nums[i]` | `current_sum = max(nums[i], current_sum + nums[i])` | `max_sum` |
| :---: | :---: | :---: | :---: |
| 1 | 1 | `max(1, -2 + 1) = 1` | 1 |
| 2 | -3 | `max(-3, 1 - 3) = -2` | 1 |
| 3 | 4 | `max(4, -2 + 4) = 4` | 4 |
| 4 | -1 | `max(-1, 4 - 1) = 3` | 4 |
| 5 | 2 | `max(2, 3 + 2) = 5` | 5 |
| 6 | 1 | `max(1, 5 + 1) = 6` | 6 |
| 7 | -5 | `max(-5, 6 - 5) = 1` | 6 |
| 8 | 4 | `max(4, 1 + 4) = 5` | 6 |

**Final Output:** `6`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single pass through `nums`.
- **Space Complexity:** `O(1)`
  - Only two integer variables (`current_sum`, `max_sum`) are used.

---

## Key Learnings

- **Kadane's Algorithm** is a classic dynamic programming pattern for maximum contiguous subarray problems.
- Initializing `current_sum` and `max_sum` to `nums[0]` (instead of `0`) safely handles all-negative inputs.
- Deciding between extending vs restarting at each index achieves optimal **`O(n)` time** and **`O(1)` space** (`0 ms` runtime on LeetCode).

---

## Conclusion

This solution finds the maximum subarray sum optimally in **`O(n)` time** and **`O(1)` space** using **Kadane's Algorithm**.
