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

## Solution (Recursion)

### Idea

Directly translate the mathematical recurrence relation into a recursive function:

- **Base Case:** If `n == 0` or `n == 1`, return `n`.
- **Recursive Case:** Otherwise, return `fib(n - 1) + fib(n - 2)`.

### Python Code

```python
class Solution(object):
    def fib(self, n):
        if n==0 or n==1:
            return n

        return self.fib(n-1) + self.fib(n-2)
```

### Step-by-Step Explanation

#### 1. Base Case
```python
if n==0 or n==1:
    return n
```
- When `n` is `0`, `F(0) = 0`.
- When `n` is `1`, `F(1) = 1`.
- This stops the recursion from continuing infinitely.

#### 2. Recursive Step
```python
return self.fib(n-1) + self.fib(n-2)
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
  - Each call branches into two recursive calls (`fib(n-1)` and `fib(n-2)`), creating an exponential recursion tree.
- **Space Complexity:** `O(n)`
  - Due to the recursion call stack reaching a maximum depth of `n`.

### Note on Performance

- Plain recursion recomputes overlapping subproblems (e.g., `fib(2)` and `fib(1)` are evaluated multiple times).
- It passes cleanly here because of the small constraint (`0 <= n <= 30`). For larger `n`, **memoization** or **iterative DP** is preferred to achieve `O(n)` time.

---

## Key Learnings

- Base cases are essential to terminate recursive calls properly.
- Naive recursion mirrors the recurrence relation directly and is easy to read, but suffers from **overlapping subproblems** (`O(2ⁿ)` time).
- Understanding the recursion tree makes it clear why repeated subproblems increase time complexity.

---

## Conclusion

This recursive solution directly implements the Fibonacci recurrence relation with clean base cases (`n == 0` and `n == 1`) and works well within the problem's constraint (`0 <= n <= 30`), taking **`O(2ⁿ)` time** and **`O(n)` call stack space**.
