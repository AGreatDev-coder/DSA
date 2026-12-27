# Missing Number

- **LeetCode Problem:** [268. Missing Number](https://leetcode.com/problems/missing-number/)
- **Difficulty:** Easy
- **Topics:** Array, Math, Bit Manipulation

---

## Problem Description

Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return *the only number in the range that is missing from the array*.

### Examples

#### Example 1
**Input:**
```text
nums = [3, 0, 1]
```

**Output:**
```text
2
```

**Explanation:** `n = 3` since there are `3` numbers, so all numbers are in the range `[0, 3]`. `2` is the missing number in the range since it does not appear in `nums`.

#### Example 2
**Input:**
```text
nums = [0, 1]
```

**Output:**
```text
2
```

**Explanation:** `n = 2` since there are `2` numbers, so all numbers are in the range `[0, 2]`. `2` is the missing number in the range since it does not appear in `nums`.

#### Example 3
**Input:**
```text
nums = [9, 6, 4, 2, 3, 5, 7, 0, 1]
```

**Output:**
```text
8
```

**Explanation:** `n = 9`, so the range is `[0, 9]`. `8` is the only number missing from `nums`.

---

## Optimal Solution (Gauss Sum Formula)

### Idea

The expected sum of all integers from `0` to `n` is given by Gauss's formula:

$$\text{actual} = \frac{n \cdot (n + 1)}{2}$$

If we compute the actual sum of elements present in `nums` (`sum1`), the missing number is simply the difference:

```text
ans = actual - sum1
```

### Python Code

```python
class Solution(object):
    def missingNumber(self, nums):
        sum1=0
        actual=0
        n=len(nums)
        actual =n*(n+1)//2
        for j in nums:
            sum1=sum1+j
        ans=actual-sum1
        return ans
```

### Step-by-Step Explanation

#### 1. Initialize Variables and Compute Expected Sum
```python
sum1=0
actual=0
n=len(nums)
actual =n*(n+1)//2
```
- `n` is the length of `nums`.
- `actual` stores the sum of all integers in `[0, n]` using integer division (`//`).

#### 2. Compute Sum of Elements in `nums`
```python
for j in nums:
    sum1=sum1+j
```
Traverses `nums` once and accumulates the sum of all present numbers in `sum1`.

#### 3. Subtract to Find Missing Number
```python
ans=actual-sum1
return ans
```
The difference between the expected sum and the observed sum is the exact missing number.

---

### Dry Run (`nums = [3, 0, 1]`)

- `n = len(nums) = 3`
- `actual = 3 * (3 + 1) // 2 = 12 // 2 = 6`
- Summing `nums`:
  - `j = 3` → `sum1 = 3`
  - `j = 0` → `sum1 = 3`
  - `j = 1` → `sum1 = 4`
- `ans = actual - sum1 = 6 - 4 = 2`
- **Final Output:** `2`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Single pass over `nums` to compute `sum1`; computing `actual` takes `O(1)`.
- **Space Complexity:** `O(1)`
  - Only a few scalar variables (`sum1`, `actual`, `n`, `ans`) are used.

---

## Key Learnings

- Gauss's sum formula `n * (n + 1) // 2` solves missing-number problems cleanly without sorting or HashSets.
- Using `//` ensures integer arithmetic instead of floating-point division.
- Achieves optimal **`O(n)` time** and **`O(1)` space** in a single pass.

---

## Conclusion

This solution finds the missing number optimally in **`O(n)` time** and **`O(1)` space** by subtracting the sum of the array from the expected sum of `[0, n]`.
