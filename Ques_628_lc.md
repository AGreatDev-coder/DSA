# Maximum Product of Three Numbers

- **LeetCode Problem:** [628. Maximum Product of Three Numbers](https://leetcode.com/problems/maximum-product-of-three-numbers/)
- **Difficulty:** Easy
- **Topics:** Array, Math, Sorting

---

## Problem Description

You are given an integer array `nums`.

Find three numbers whose product is **maximum** and return the **maximum** product.

### Examples

#### Example 1
**Input:**
```text
nums = [1, 2, -3]
```

**Output:**
```text
-6
```

**Explanation:** The only three numbers are `1`, `2`, and `-3`, so the maximum product is `1 * 2 * -3 = -6`.

#### Example 2
**Input:**
```text
nums = [1, 2, 3, 4]
```

**Output:**
```text
24
```

**Explanation:** The largest product comes from the three greatest numbers: `2 * 3 * 4 = 24`.

#### Example 3
**Input:**
```text
nums = [-1, -2, -3]
```

**Output:**
```text
-6
```

---

## Optimal Solution (Track Top 3 Maximums & Bottom 2 Minimums)

### Idea

Because negative numbers multiplied together produce a positive number, the maximum product of three numbers can come from only **two candidates**:

1. **`pos1 = maxi1 * maxi2 * maxi3`** — the product of the **three largest** numbers.
2. **`pos2 = maxi1 * mini1 * mini2`** — the product of the **largest** number and the **two smallest (most negative)** numbers.

By finding these 5 values in linear time without sorting, we achieve **`O(n)` time** and **`O(1)` space**.

### Python Code

```python
class Solution(object):
    def maximumProduct(self, nums):
        maxi1=float("-inf")
        maxi2=float("-inf")
        maxi3=float("-inf")
        n=len(nums)
        for i in range (n):
            if nums[i]>maxi1:
                maxi3=maxi2
                maxi2=maxi1
                maxi1=nums[i]
            elif nums[i]>maxi2:
                maxi3=maxi2
                maxi2=nums[i]
            elif nums[i]>maxi3:
                maxi3=nums[i]
        mini1=float("inf")
        mini2=float("inf")
        for j in range(n):
            if nums[j]<mini1:
                mini2=mini1
                mini1=nums[j]
            elif nums[j]<mini2:
                mini2=nums[j]
        pos1=maxi1*maxi2*maxi3
        pos2=maxi1*mini1*mini2
        ans=max(pos1,pos2)
        return ans
```

### Step-by-Step Explanation

#### 1. Track Top Three Maximums (`maxi1 >= maxi2 >= maxi3`)
```python
maxi1=float("-inf")
maxi2=float("-inf")
maxi3=float("-inf")
n=len(nums)
for i in range (n):
    if nums[i]>maxi1:
        maxi3=maxi2
        maxi2=maxi1
        maxi1=nums[i]
    elif nums[i]>maxi2:
        maxi3=maxi2
        maxi2=nums[i]
    elif nums[i]>maxi3:
        maxi3=nums[i]
```
Shift the previous maximums down whenever a larger element is found so `maxi1`, `maxi2`, and `maxi3` always hold the three largest values (duplicates included).

#### 2. Track Bottom Two Minimums (`mini1 <= mini2`)
```python
mini1=float("inf")
mini2=float("inf")
for j in range(n):
    if nums[j]<mini1:
        mini2=mini1
        mini1=nums[j]
    elif nums[j]<mini2:
        mini2=nums[j]
```
Shift `mini1` into `mini2` whenever a smaller element is found so `mini1` and `mini2` hold the two smallest values.

#### 3. Compare Both Candidate Products
```python
pos1=maxi1*maxi2*maxi3
pos2=maxi1*mini1*mini2
ans=max(pos1,pos2)
return ans
```
Compute both possible maximum products and return the larger one.

---

### Dry Run

#### Case 1: `nums = [1, 2, 3, 4]`
- Top 3 maximums: `maxi1 = 4`, `maxi2 = 3`, `maxi3 = 2`
- Bottom 2 minimums: `mini1 = 1`, `mini2 = 2`
- `pos1 = 4 * 3 * 2 = 24`
- `pos2 = 4 * 1 * 2 = 8`
- `ans = max(24, 8) = 24`
- **Output:** `24`

#### Case 2: `nums = [-10, -10, 5, 2]` (Two Large Negatives)
- Top 3 maximums: `maxi1 = 5`, `maxi2 = 2`, `maxi3 = -10`
- Bottom 2 minimums: `mini1 = -10`, `mini2 = -10`
- `pos1 = 5 * 2 * (-10) = -100`
- `pos2 = 5 * (-10) * (-10) = 500`
- `ans = max(-100, 500) = 500`
- **Output:** `500`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Two linear passes over `nums` (`O(n) + O(n) = O(n)`), faster than sorting (`O(n log n)`).
- **Space Complexity:** `O(1)`
  - Only a constant number of variables (`maxi1`, `maxi2`, `maxi3`, `mini1`, `mini2`, `pos1`, `pos2`, `ans`) are used.

---

## Key Learnings

- When negative numbers are allowed, the product of two very small negatives and the largest positive can beat the product of the top three positives.
- Using `float("-inf")` and `float("inf")` initializes extreme trackers cleanly for any integer values.
- Tracking fixed top-`k` / bottom-`k` values directly avoids sorting and achieves optimal **`O(n)` time** and **`O(1)` space**.

---

## Conclusion

This solution finds the maximum product of three numbers optimally in **`O(n)` time** and **`O(1)` space** by tracking the three largest and two smallest elements and returning `max(maxi1 * maxi2 * maxi3, maxi1 * mini1 * mini2)`.
