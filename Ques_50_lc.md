# Pow(x, n)

- **LeetCode Problem:** [50. Pow(x, n)](https://leetcode.com/problems/powx-n/)
- **Difficulty:** Medium
- **Topics:** Math, Recursion

---

## Problem Description

Implement `pow(x, n)`, which calculates `x` raised to the power `n` (i.e., `xⁿ`).

### Examples

#### Example 1
**Input:**
```text
x = 2.00000, n = 10
```

**Output:**
```text
1024.00000
```

#### Example 2
**Input:**
```text
x = 2.10000, n = 3
```

**Output:**
```text
9.26100
```

#### Example 3
**Input:**
```text
x = 2.00000, n = -2
```

**Output:**
```text
0.25000
```

**Explanation:** `2⁻² = 1/2² = 1/4 = 0.25`

### Constraints

- `-100.0 < x < 100.0`
- `-2³¹ <= n <= 2³¹ - 1`
- `n` is an integer.
- Either `x` is not zero or `n > 0`.
- `-10⁴ <= xⁿ <= 10⁴`

---

## Solution (Python Exponentiation Operator)

### Idea

Python provides the built-in exponentiation operator `**`, which computes `xⁿ` directly for positive, zero, and negative integer exponents using **binary exponentiation** internally.

### Python Code

```python
class Solution(object):
    def myPow(self, x, n):
        return x**n
```

### Step-by-Step Explanation

#### 1. Compute `x**n`
```python
return x**n
```
- When `n > 0`, it raises `x` to the positive power `n`.
- When `n == 0`, it returns `1.0`.
- When `n < 0`, it automatically handles negative exponents as `1 / x|ⁿ|` (e.g., `2.0 ** -2 == 0.25`).

---

### Dry Run

| `x` | `n` | Computation | Output |
| :---: | :---: | :--- | :---: |
| `2.00000` | `10` | `2.0 ** 10` | `1024.00000` |
| `2.10000` | `3` | `2.1 ** 3` | `9.26100` |
| `2.00000` | `-2` | `1 / (2.0 ** 2)` | `0.25000` |

---

### Complexity Analysis

- **Time Complexity:** `O(log |n|)`
  - Python's built-in float exponentiation (`**`) uses exponentiation by squaring internally.
- **Space Complexity:** `O(1)`
  - No extra data structures are allocated.

### Note

- In Python, `x**n` is concise and accepted with `0 ms` runtime.
- In coding interviews, interviewers often ask you to implement exponentiation **without** using the built-in `**` operator (using manual **Binary Exponentiation**).

---

## Key Learnings

- Python's `**` operator natively handles positive, zero, and negative exponents.
- Exponentiation by squaring reduces power calculation from `O(|n|)` multiplications down to `O(log |n|)`.
- Always be aware of whether an interview expects a manual binary exponentiation implementation instead of built-in operators.

---

## Conclusion

Using Python's built-in `**` operator solves `Pow(x, n)` cleanly in a single line with **`O(log |n|)` time** and **`O(1)` space**.
