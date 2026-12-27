# Fibonacci Number

- **LeetCode Problem:** [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)
- **Difficulty:** Easy
- **Topics:** Math, Dynamic Programming, Recursion, Memoization

---

## Problem Description

The **Fibonacci numbers**, commonly denoted `F(n)`, form a sequence called the **Fibonacci sequence**, such that each number is the sum of the two preceding ones, starting from `0` and `1`. That is:

```text
F(0) = 0, F(1) = 1
F(n) = F(n - 1) + F(n - 2), for n > 1.
```

Given `n`, calculate `F(n)`.

### Examples

#### Example 1
**Input:**
```text
n = 2
```

**Output:**
```text
1
```

**Explanation:** `F(2) = F(1) + F(0) = 1 + 0 = 1`.

#### Example 2
**Input:**
```text
n = 3
```

**Output:**
```text
2
```

**Explanation:** `F(3) = F(2) + F(1) = 1 + 1 = 2`.

#### Example 3
**Input:**
```text
n = 4
```

**Output:**
```text
3
```

**Explanation:** `F(4) = F(3) + F(2) = 2 + 1 = 3`.

### Constraints

- `0 <= n <= 30`

---

## Approach 1: Recursion

### Idea

Directly translate the mathematical recurrence relation into a recursive function:

- **Base Case:** If `n == 0` or `n == 1`, return `n`.
- **Recursive Case:** Otherwise, return `fib(n - 1) + fib(n - 2)`.

### Python Code

```python
class Solution(object):
    def fib(self, n):
        if n == 0 or n == 1:
            return n

        return self.fib(n - 1) + self.fib(n - 2)
```

### Step-by-Step Explanation

#### 1. Base Case
```python
if n == 0 or n == 1:
    return n
```
- When `n` is `0`, `F(0) = 0`.
- When `n` is `1`, `F(1) = 1`.
- This stops the recursion from continuing infinitely.

#### 2. Recursive Step
```python
return self.fib(n - 1) + self.fib(n - 2)
```
Breaks the problem into two smaller subproblems and returns their sum until both reach the base cases.

---

### Dry Run (`n = 4`)

**Recursion Tree:**
```text
            fib(4)
           /      \
       fib(3)     fib(2)
       /    \     /    \
   fib(2) fib(1) fib(1) fib(0)
   /    \
fib(1) fib(0)
```

- `fib(0) = 0`, `fib(1) = 1`
- `fib(2) = fib(1) + fib(0) = 1 + 0 = 1`
- `fib(3) = fib(2) + fib(1) = 1 + 1 = 2`
- `fib(4) = fib(3) + fib(2) = 2 + 1 = 3`

**Final Output:** `3`

---

### Complexity Analysis

- **Time Complexity:** `O(2ⁿ)`
  - Each call branches into two recursive calls (`fib(n - 1)` and `fib(n - 2)`), creating an exponential recursion tree.
- **Space Complexity:** `O(n)`
  - Due to the recursion call stack reaching a maximum depth of `n`.

### Disadvantages of Plain Recursion

- **Exponential Time Complexity (`O(2ⁿ)`):** Even for moderate values of `n`, the number of calls grows very rapidly.
- **Repeated Subproblems:** Values like `fib(2)` and `fib(1)` are recomputed multiple times instead of being reused.
- **Extra Call Stack Space (`O(n)`):** Deep recursion consumes stack memory.
- **Works Only for Small Constraints:** Accepted here because `0 <= n <= 30`; for larger `n`, it would cause Time Limit Exceeded (TLE).

---

## Approach 2: Optimal Solution (Iterative / Space-Optimized DP)

### Idea

Since `F(n)` only depends on the previous two values (`F(n - 1)` and `F(n - 2)`), we can compute the sequence iteratively using just two variables in **`O(n)` time** and **`O(1)` space**.

### Python Code

```python
class Solution(object):
    def fib(self, n):
        if n == 0 or n == 1:
            return n

        prev2, prev1 = 0, 1
        for _ in range(2, n + 1):
            curr = prev1 + prev2
            prev2, prev1 = prev1, curr

        return prev1
```

### Complexity Analysis

- **Time Complexity:** `O(n)` — single loop from `2` to `n`.
- **Space Complexity:** `O(1)` — only a constant number of variables are used.

---

## Comparison: Recursion vs Iterative DP

| Parameter | Recursion | Iterative DP (Optimal) |
| :--- | :--- | :--- |
| **Technique** | Top-down recursive calls | Bottom-up two variables |
| **Time Complexity** | `O(2ⁿ)` | `O(n)` |
| **Space Complexity** | `O(n)` (call stack) | `O(1)` |
| **Repeated Work** | Recomputes subproblems | Each value computed once |
| **Scalability** | Slow for large `n` | Fast for large `n` |

---

## Key Learnings

- Base cases are essential to terminate recursive calls properly.
- Naive recursion directly mirrors the recurrence relation but suffers from **overlapping subproblems** (`O(2ⁿ)` time).
- Keeping only the last two states reduces Fibonacci computation to **`O(n)` time** and **`O(1)` space**.

---

## Conclusion

The recursive solution directly matches the definition of Fibonacci numbers and works cleanly for small inputs (`n <= 30`), while the iterative dynamic programming approach eliminates redundant calls to achieve optimal **`O(n)` time** and **`O(1)` space**.
