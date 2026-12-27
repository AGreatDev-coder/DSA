# N-th Tribonacci Number

- **LeetCode Problem:** [1137. N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/)
- **Difficulty:** Easy
- **Topics:** Math, Dynamic Programming, Memoization

---

## Problem Description

The Tribonacci sequence `Tₙ` is defined as follows:

```text
T₀ = 0, T₁ = 1, T₂ = 1, and Tₙ₊₃ = Tₙ + Tₙ₊₁ + Tₙ₊₂ for n >= 0.
```

Given `n`, return the value of `Tₙ`.

### Examples

#### Example 1
**Input:**
```text
n = 4
```

**Output:**
```text
4
```

**Explanation:**
- `T_3 = 0 + 1 + 1 = 2`
- `T_4 = 1 + 1 + 2 = 4`

#### Example 2
**Input:**
```text
n = 25
```

**Output:**
```text
1389537
```

### Constraints

- `0 <= n <= 37`
- The answer is guaranteed to fit within a 32-bit integer, i.e., `answer <= 2³¹ - 1`.

---

## Optimal Solution (Iterative / Space-Optimized DP)

### Idea

Each Tribonacci number depends only on the **previous three** values (`Tₙ₋₃`, `Tₙ₋₂`, and `Tₙ₋₁`).

Instead of storing the entire sequence in an array or recomputing values with recursion, we can track just three variables (`a`, `b`, `c`) and roll them forward in a single loop from `3` to `n`.

### Python Code

```python
class Solution(object):
    def tribonacci(self, n):
        if n==0:
            return 0

        if n==1 or n==2:
            return 1

        a,b,c = 0,1,1
        for i in range(3,n+1):
            d = a+b+c
            a=b
            b=c
            c=d
        return c
```

### Step-by-Step Explanation

#### 1. Handle Base Cases
```python
if n==0:
    return 0

if n==1 or n==2:
    return 1
```
Directly return the known initial values: `T₀ = 0`, `T₁ = 1`, and `T₂ = 1`.

#### 2. Initialize Rolling Variables
```python
a,b,c = 0,1,1
```
Store the first three Tribonacci numbers (`T₀`, `T₁`, `T₂`).

#### 3. Compute Next Values Iteratively
```python
for i in range(3,n+1):
    d = a+b+c
    a=b
    b=c
    c=d
```
- Compute the next Tribonacci number `d = a + b + c`.
- Shift the window forward by one step: `a` becomes `b`, `b` becomes `c`, and `c` becomes `d`.

#### 4. Return Result
```python
return c
```
After the loop finishes at `i = n`, `c` holds `Tₙ`.

---

### Dry Run (`n = 4`)

- Base case checks fail (`n` is not `0`, `1`, or `2`).
- Initialize: `a = 0`, `b = 1`, `c = 1`.

| `i` | `d = a + b + c` | Updated `a` | Updated `b` | Updated `c` |
| :---: | :---: | :---: | :---: | :---: |
| 3 | `0 + 1 + 1 = 2` | 1 | 1 | 2 |
| 4 | `1 + 1 + 2 = 4` | 1 | 2 | 4 |

- **Final Output:** `4`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - The loop runs once for each value from `3` to `n`.
- **Space Complexity:** `O(1)`
  - Only four integer variables (`a`, `b`, `c`, `d`) are used regardless of `n`.

---

## Key Learnings

- When a recurrence depends only on the last `k` states (here `k = 3`), dynamic programming can be space-optimized to **`O(1)`** using rolling variables.
- Iterative bottom-up computation completely avoids overlapping subproblems and recursion stack overhead.
- Base cases must be handled before entering the loop so smaller inputs (`0`, `1`, `2`) return immediately.

---

## Conclusion

This space-optimized iterative solution computes `Tₙ` cleanly and optimally in **`O(n)` time** and **`O(1)` space** (`0 ms` runtime on LeetCode).
