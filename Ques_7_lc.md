# Reverse Integer

- **LeetCode Problem:** [7. Reverse Integer](https://leetcode.com/problems/reverse-integer/)
- **Difficulty:** Medium
- **Topics:** Math

---

## Problem Description

Given a signed 32-bit integer `x`, return `x` with its digits reversed. If reversing `x` causes the value to go outside the signed 32-bit integer range `[-2³¹, 2³¹ - 1]`, then return `0`.

Assume the environment does not allow you to store 64-bit integers (signed or unsigned).

### Examples

#### Example 1
**Input:**
```text
x = 123
```

**Output:**
```text
321
```

#### Example 2
**Input:**
```text
x = -123
```

**Output:**
```text
-321
```

#### Example 3
**Input:**
```text
x = 120
```

**Output:**
```text
21
```

### Constraints

- `-2³¹ <= x <= 2³¹ - 1` (i.e., `-2147483648 <= x <= 2147483647`)

---

## Optimal Solution (Digit Extraction + Overflow Check)

### Idea

We can reverse the integer digit by digit using modulo (`% 10`) and integer division (`// 10`), while preserving its sign separately.

The key challenge is preventing **32-bit signed integer overflow** *before* multiplying `new_num` by `10`:

> Since `INT_MAX = 2147483647`, before doing `new_num = new_num * 10 + rem`, we check:
> - `new_num > 214748364`, or
> - `new_num == 214748364` and `rem > 7`.
>
> If either condition is true, adding the next digit would exceed the 32-bit signed integer limit, so we return `0`.

### Python Code

```python
class Solution(object):
    def reverse(self, x):
        neg = 0

        if x < 0:
            neg = 1
            x = -x

        new_num = 0

        while x > 0:
            rem = x % 10

            if new_num > 214748364 or (new_num == 214748364 and rem > 7):
                return 0

            new_num = new_num * 10 + rem
            x = x // 10

        if neg == 1:
            new_num = -new_num

        return new_num
```

### Step-by-Step Explanation

#### 1. Track and Handle Sign
```python
neg = 0

if x < 0:
    neg = 1
    x = -x
```
Store whether `x` is negative using the flag `neg`, then convert `x` to a positive number so digit extraction works uniformly with `% 10` and `// 10`.

#### 2. Initialize Reversed Number
```python
new_num = 0
```
Start with `new_num = 0` to build the reversed integer digit by digit.

#### 3. Extract Digits in a Loop
```python
while x > 0:
    rem = x % 10
```
Extract the last digit (`rem`) of `x` on each iteration.

#### 4. Check for 32-bit Integer Overflow
```python
if new_num > 214748364 or (new_num == 214748364 and rem > 7):
    return 0
```
Check before updating `new_num`:
- If `new_num > 214748364`, then `new_num * 10 + rem` will definitely be `>= 2147483650 > 2147483647`.
- If `new_num == 214748364` and `rem > 7`, then `new_num * 10 + rem >= 2147483648 > 2147483647`.
- In either case, return `0` immediately.

*(Note: For the minimum 32-bit value `x = -2147483648`, its reversed magnitude exceeds `2147483647`, so returning `0` here is also correct.)*

#### 5. Append Digit and Remove Last Digit from `x`
```python
new_num = new_num * 10 + rem
x = x // 10
```
Shift `new_num` left by one decimal place, add `rem`, and drop the last digit from `x`.

#### 6. Restore Sign and Return
```python
if neg == 1:
    new_num = -new_num

return new_num
```
If the original input was negative, negate `new_num` back, then return the final reversed integer.

---

### Dry Run

#### Case 1: Normal Negative Number (`x = -123`)

- `x < 0` → `neg = 1`, `x = 123`
- `new_num = 0`

| Iteration | `x` | `rem = x % 10` | Overflow Check | `new_num` | Updated `x = x // 10` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 123 | 3 | False | `0 * 10 + 3 = 3` | 12 |
| 2 | 12 | 2 | False | `3 * 10 + 2 = 32` | 1 |
| 3 | 1 | 1 | False | `32 * 10 + 1 = 321` | 0 |

- Loop ends (`x == 0`)
- `neg == 1` → `new_num = -321`
- **Final Output:** `-321`

#### Case 2: Overflow Example (`x = 1534236469`)

- Reversing builds `new_num = 964632435`
- Next iteration: `rem = 1`
- Check: `new_num > 214748364` → `964632435 > 214748364` is **True**
- **Final Output:** `0`

#### Case 3: Trailing Zero (`x = 120`)

- Iteration 1: `rem = 0`, `new_num = 0`, `x = 12`
- Iteration 2: `rem = 2`, `new_num = 2`, `x = 1`
- Iteration 3: `rem = 1`, `new_num = 21`, `x = 0`
- **Final Output:** `21`

---

### Complexity Analysis

- **Time Complexity:** `O(log₁₀ |x|)`
  - The loop runs once for each digit in `x`. Since a 32-bit integer has at most `10` digits, this is effectively `O(1)` for fixed 32-bit integers.
- **Space Complexity:** `O(1)`
  - Only a few integer variables (`neg`, `new_num`, `rem`) are used.

---

## Key Learnings

- Handling the sign separately simplifies modulo (`%`) and floor division (`//`) logic across languages.
- Always check for **integer overflow before** multiplying and adding the next digit (`new_num * 10 + rem`).
- Trailing zeros in the input are automatically dropped when building the reversed number arithmetically.
- Reversing an integer mathematically takes `O(log₁₀ |x|)` time and `O(1)` space without converting it to a string.

---

## Conclusion

This solution reverses a signed 32-bit integer cleanly in **`O(log₁₀ |x|)` time** and **`O(1)` space** using basic arithmetic (`% 10` and `// 10`) along with a proactive overflow check against `INT_MAX` (`2147483647`).
