# Happy Number

- **LeetCode Problem:** [202. Happy Number](https://leetcode.com/problems/happy-number/)
- **Difficulty:** Easy
- **Topics:** Hash Table, Math, Two Pointers (Floyd's Cycle Detection)

---

## Problem Description

Write an algorithm to determine if a number `n` is **happy**.

A **happy number** is a number defined by the following process:

1. Starting with any positive integer, replace the number by the **sum of the squares of its digits**.
2. Repeat the process until the number equals `1` (where it will stay), or it **loops endlessly in a cycle** which does not include `1`.
3. Those numbers for which this process ends in `1` are **happy**.

Return `true` if `n` is a happy number, and `false` if not.

### Examples

#### Example 1
**Input:**
```text
n = 19
```

**Output:**
```text
true
```

**Explanation:**
- `1² + 9² = 82`
- `8² + 2² = 68`
- `6² + 8² = 100`
- `1² + 0² + 0² = 1`

#### Example 2
**Input:**
```text
n = 2
```

**Output:**
```text
false
```

### Constraints

- `1 <= n <= 2³¹ - 1`

---

## Optimal Solution (Floyd's Cycle Detection / Fast & Slow Pointers)

### Idea

When repeatedly replacing `n` with the sum of the squares of its digits, there are only two possible outcomes:

1. The sequence eventually reaches **`1`** (happy number).
2. The sequence enters a **cycle** that does not contain `1` (not a happy number).

Instead of storing every visited number in a HashSet (`O(log n)` space), we can detect a cycle in **`O(1)` space** using **Floyd's Cycle Detection Algorithm (Tortoise and Hare)**:

> - A **`slow`** pointer moves **1 step** at a time (`getNext(slow)`).
> - A **`fast`** pointer moves **2 steps** at a time (`getNext(getNext(fast))`).
> - If `fast` reaches `1`, the number is **happy**.
> - If `slow` meets `fast` before reaching `1`, a **cycle** exists and the number is **not happy**.

### Python Code

```python
class Solution(object):
    def getNext(self, n):
        temp_sum = 0
        while n > 0:
            rem = n % 10
            temp_sum += rem ** 2
            n = n // 10
        return temp_sum

    def isHappy(self, n):
        slow = self.getNext(n)
        fast = self.getNext(self.getNext(n))

        while slow != fast and fast != 1:
            slow = self.getNext(slow)
            fast = self.getNext(self.getNext(fast))

        return fast == 1
```

### Step-by-Step Explanation

#### 1. Helper Function `getNext(n)`
```python
def getNext(self, n):
    temp_sum = 0
    while n > 0:
        rem = n % 10
        temp_sum += rem ** 2
        n = n // 10
    return temp_sum
```
- Extracts each digit of `n` using `n % 10`.
- Adds the square of the digit (`rem ** 2`) to `temp_sum`.
- Removes the last digit using `n // 10`.
- Returns the resulting sum of squares.

#### 2. Initialize Slow and Fast Pointers
```python
slow = self.getNext(n)
fast = self.getNext(self.getNext(n))
```
- `slow` starts 1 step ahead of `n`.
- `fast` starts 2 steps ahead of `n`.

#### 3. Move Pointers Until Convergence or `1`
```python
while slow != fast and fast != 1:
    slow = self.getNext(slow)
    fast = self.getNext(self.getNext(fast))
```
- On each iteration, `slow` advances by 1 step and `fast` advances by 2 steps.
- The loop stops as soon as either:
  - `fast == 1` (meaning `1` has been reached), or
  - `slow == fast` (meaning both pointers met inside a cycle).

#### 4. Return Result
```python
return fast == 1
```
- Returns `True` if the process reached `1`, otherwise `False` (a cycle was detected).

---

### Dry Run

#### Case 1: Happy Number (`n = 19`)

**Sequence:** `19 → 82 → 68 → 100 → 1`

- Initial: `slow = getNext(19) = 82`, `fast = getNext(getNext(19)) = 68`

| Iteration | `slow` (1 step) | `fast` (2 steps) | Condition (`slow != fast and fast != 1`) |
| :---: | :---: | :---: | :---: |
| Start | 82 | 68 | True |
| 1 | `getNext(82) = 68` | `getNext(getNext(68)) = 1` | False (`fast == 1`) |

- Loop ends because `fast == 1`.
- **Final Output:** `True`

#### Case 2: Not a Happy Number (`n = 2`)

**Sequence:** `2 → 4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4 → ...`

- Initial: `slow = getNext(2) = 4`, `fast = getNext(getNext(2)) = 16`

| Iteration | `slow` (1 step) | `fast` (2 steps) | Condition (`slow != fast and fast != 1`) |
| :---: | :---: | :---: | :---: |
| Start | 4 | 16 | True |
| 1 | 16 | 58 | True |
| 2 | 37 | 145 | True |
| 3 | 58 | 20 | True |
| 4 | 89 | 16 | True |
| 5 | 145 | 58 | True |
| 6 | 42 | 145 | True |
| 7 | 20 | 20 | False (`slow == fast`) |

- Loop ends because `slow == fast` (cycle detected at `20`).
- **Final Output:** `False`

---

### Complexity Analysis

- **Time Complexity:** `O(log n)`
  - Finding the next number using `getNext(n)` takes `O(log₁₀ n)` time since a number `n` has `⌊log₁₀ n⌋ + 1` digits.
  - Once `n` is processed a few times, its value drops rapidly below a small constant upper bound (for example, even a 10-digit number like `9999999999` maps to `10 × 81 = 810`, and numbers `<= 243` stay bounded).
  - Therefore, the cycle detection runs in a constant number of steps after the first step, giving an overall time complexity of `O(log n)`.
- **Space Complexity:** `O(1)`
  - Unlike the HashSet approach, Floyd's Cycle Detection only uses a few variables (`slow`, `fast`, `temp_sum`, `rem`), requiring no extra data structure.

---

## Key Learnings

- Repeated state transitions on bounded values can be modeled as a **linked list / implicit graph** where a cycle means an infinite loop.
- **Floyd's Cycle Detection (slow & fast pointers)** detects cycles in **`O(1)` space**, improving over HashSet-based cycle detection.
- Separating the transition logic into a helper method (`getNext`) makes the code clean, readable, and easy to reason about.
- A number cannot grow forever under the sum-of-squares-of-digits operation, guaranteeing the algorithm always terminates.

---

## Conclusion

This solution determines whether a number is happy optimally in **`O(log n)` time** and **`O(1)` space** by combining digit extraction (`getNext`) with **Floyd's Cycle Detection Algorithm** to catch loops without extra memory.
