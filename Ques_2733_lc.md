# Neither Minimum nor Maximum

- **LeetCode Problem:** [2733. Neither Minimum nor Maximum](https://leetcode.com/problems/neither-minimum-nor-maximum/)
- **Difficulty:** Easy
- **Topics:** Array, Sorting

---

## Problem Description

Given an integer array `nums` containing **distinct positive** integers, find and return **any** number from the array that is neither the **minimum** nor the **maximum** value in the array, or `-1` if there is no such number.

Return *the selected integer*.

### Examples

#### Example 1
**Input:**
```text
nums = [3, 2, 1, 4]
```

**Output:**
```text
2
```

**Explanation:** In this example, the minimum value is `1` and the maximum value is `4`. Therefore, either `2` or `3` can be valid answers.

#### Example 2
**Input:**
```text
nums = [1, 2]
```

**Output:**
```text
-1
```

**Explanation:** Since there is no number in `nums` that is neither the maximum nor the minimum, we cannot select a number that satisfies the given condition. Therefore, there is no answer.

#### Example 3
**Input:**
```text
nums = [2, 1, 3]
```

**Output:**
```text
2
```

**Explanation:** Since `2` is neither the maximum nor the minimum value in `nums`, it is the only valid answer.

### Constraints

- `1 <= nums.length <= 100`
- All values in `nums` are distinct positive integers.

---

## Solution (Find Min & Max in Linear Passes)

### Idea

First find the maximum (`maxi`) and minimum (`mini`) elements in `nums`. Then traverse `nums` once more and return the **first element** that is neither equal to `mini` nor equal to `maxi`.

If no such element exists (for example, when `nums` has only `1` or `2` elements), return `-1`.

### Python Code

```python
class Solution(object):
    def findNonMinOrMax(self, nums):
        n=len(nums)
        maxi=float("-inf")
        mini=float("inf")

        for i in range (n):
            if nums[i]>maxi:
                maxi=nums[i]

        for i in range (n):
            if nums[i]<mini:
                mini=nums[i]

        for i in range(n):
            if nums[i]!=mini and nums[i]!=maxi:
                return nums[i]

        return -1
```

### Step-by-Step Explanation

#### 1. Initialize Length, Maximum, and Minimum
```python
n=len(nums)
maxi=float("-inf")
mini=float("inf")
```
- `maxi` starts at negative infinity so any element in `nums` will replace it.
- `mini` starts at positive infinity so any element in `nums` will replace it.

#### 2. Find the Maximum Element
```python
for i in range (n):
    if nums[i]>maxi:
        maxi=nums[i]
```
Traverses `nums` to compute the largest value (`maxi`).

#### 3. Find the Minimum Element
```python
for i in range (n):
    if nums[i]<mini:
        mini=nums[i]
```
Traverses `nums` to compute the smallest value (`mini`).

#### 4. Find a Number Neither Min nor Max
```python
for i in range(n):
    if nums[i]!=mini and nums[i]!=maxi:
        return nums[i]
```
Returns the first element that is strictly between `mini` and `maxi`.

#### 5. Fallback Return
```python
return -1
```
If the loop completes without finding any valid element (e.g., `nums.length <= 2`), return `-1`.

---

### Dry Run

#### Case 1: `nums = [3, 2, 1, 4]`
- Pass 1 (max): `maxi = 4`
- Pass 2 (min): `mini = 1`
- Pass 3 (search):
  - `i = 0`, `nums[0] = 3`: `3 != 1 and 3 != 4` → **True** → returns `3` (valid since either `2` or `3` is accepted).

#### Case 2: `nums = [1, 2]`
- Pass 1 (max): `maxi = 2`
- Pass 2 (min): `mini = 1`
- Pass 3 (search):
  - `i = 0`, `nums[0] = 1`: equals `mini` → skip
  - `i = 1`, `nums[1] = 2`: equals `maxi` → skip
- Returns `-1`.

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Three separate linear passes over `nums`, so `O(n) + O(n) + O(n) = O(n)`.
- **Space Complexity:** `O(1)`
  - Only a few scalar variables (`n`, `maxi`, `mini`, `i`) are used.

---

## Key Learnings

- Initializing `maxi = float("-inf")` and `mini = float("inf")` works safely for any range of numbers.
- Avoiding sorting keeps the solution linear (`O(n)`) instead of `O(n log n)`.
- Always handle the case where no valid element exists by returning `-1`.

---

## Conclusion

This solution finds a number that is neither the minimum nor the maximum in **`O(n)` time** and **`O(1)` space** by computing `maxi` and `mini` and returning the first element different from both.
