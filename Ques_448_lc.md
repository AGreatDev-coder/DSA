# Find All Numbers Disappeared in an Array

- **LeetCode Problem:** [448. Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/)
- **Difficulty:** Easy
- **Topics:** Array, Hash Table (Frequency Array)

---

## Problem Description

Given an array `nums` of `n` integers where `nums[i]` is in the range `[1, n]`, return an array of all the integers in the range `[1, n]` that **do not appear** in `nums`.

### Examples

#### Example 1
**Input:**
```text
nums = [4, 3, 2, 7, 8, 2, 3, 1]
```

**Output:**
```text
[5, 6]
```

**Explanation:**
- The array has length `n = 8`, so the numbers should cover `[1, 8]`.
- Numbers present: `1, 2, 3, 4, 7, 8`.
- Numbers missing: `5, 6`.

#### Example 2
**Input:**
```text
nums = [1, 1]
```

**Output:**
```text
[2]
```

### Constraints

- `n == nums.length`
- `1 <= n <= 10⁵`
- `1 <= nums[i] <= n`

---

## Optimal Solution (Frequency Table / Array)

### Idea

Since every element in `nums` lies in the range `[1, n]`, we can use a **frequency array** (`freq_table`) of size `n` initialized with `0`s to track how many times each number appears.

The main observation is:

> A number `x` maps directly to index `x - 1` in `freq_table`. After counting all occurrences, any index `i` where `freq_table[i] == 0` means the number `i + 1` is missing from `nums`.

### Python Code

```python
class Solution(object):
    def findDisappearedNumbers(self, nums):
        freq_table = [0] * len(nums)
        for i in range(len(nums)):
            freq_table[nums[i] - 1] += 1
        ans = []
        for i in range(len(freq_table)):
            if freq_table[i] == 0:
                ans.append(i + 1)
        return ans
```

### Step-by-Step Explanation

#### 1. Initialize Frequency Table
```python
freq_table = [0] * len(nums)
```
Create a list of size `n` filled with `0`s. Each index `i` represents the number `i + 1`.

#### 2. Count Occurrences
```python
for i in range(len(nums)):
    freq_table[nums[i] - 1] += 1
```
Traverse `nums` and increment the count at index `nums[i] - 1` for every number encountered.

#### 3. Initialize Result List
```python
ans = []
```
Create an empty list to store the missing numbers.

#### 4. Find Missing Numbers
```python
for i in range(len(freq_table)):
    if freq_table[i] == 0:
        ans.append(i + 1)
```
Traverse `freq_table`. Whenever an entry is still `0`, that means `i + 1` never appeared in `nums`, so append `i + 1` to `ans`.

#### 5. Return Result
```python
return ans
```
Return the list containing all disappeared numbers.

---

### Dry Run

**Input:**
```text
nums = [4, 3, 2, 7, 8, 2, 3, 1]
```

**Length (`n`):** `8`

**Initial `freq_table`:**
```text
Index:  0  1  2  3  4  5  6  7
Value: [0, 0, 0, 0, 0, 0, 0, 0]
Number: 1  2  3  4  5  6  7  8
```

**After counting occurrences in `nums`:**

| `i` | `nums[i]` | Index (`nums[i] - 1`) | Updated `freq_table` |
| :---: | :---: | :---: | :--- |
| 0 | 4 | 3 | `[0, 0, 0, 1, 0, 0, 0, 0]` |
| 1 | 3 | 2 | `[0, 0, 1, 1, 0, 0, 0, 0]` |
| 2 | 2 | 1 | `[0, 1, 1, 1, 0, 0, 0, 0]` |
| 3 | 7 | 6 | `[0, 1, 1, 1, 0, 0, 1, 0]` |
| 4 | 8 | 7 | `[0, 1, 1, 1, 0, 0, 1, 1]` |
| 5 | 2 | 1 | `[0, 2, 1, 1, 0, 0, 1, 1]` |
| 6 | 3 | 2 | `[0, 2, 2, 1, 0, 0, 1, 1]` |
| 7 | 1 | 0 | `[1, 2, 2, 1, 0, 0, 1, 1]` |

**Checking for `freq_table[i] == 0`:**
- `i = 4` → `freq_table[4] == 0` → missing number `4 + 1 = 5`
- `i = 5` → `freq_table[5] == 0` → missing number `5 + 1 = 6`

**Final Output:**
```text
[5, 6]
```

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Creating `freq_table` takes `O(n)`.
  - Populating `freq_table` takes `O(n)` (single pass over `nums`).
  - Scanning `freq_table` to collect missing numbers takes `O(n)`.
  - Overall: `O(n) + O(n) + O(n) = O(n)`.
- **Space Complexity:** `O(n)`
  - `freq_table` requires `O(n)` auxiliary space (excluding the output list `ans`).

---

## Key Learnings

- When values are bounded in the range `[1, n]`, array indices (`0` to `n - 1`) can be used directly as a hash/frequency table.
- Index mapping (`num -> num - 1` and `index -> index + 1`) avoids the overhead of a dictionary while keeping lookups `O(1)`.
- Linear time `O(n)` can be achieved cleanly in just two passes without sorting.
- Duplicates are handled automatically because incrementing their count keeps them non-zero.

---

## Conclusion

This problem is solved efficiently in **`O(n)` time** using a frequency array (`freq_table`) of size `n`. By mapping each value directly to its corresponding index (`nums[i] - 1`), we can quickly identify all numbers in `[1, n]` whose count remains `0`.
