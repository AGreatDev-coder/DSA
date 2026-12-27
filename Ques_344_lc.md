# Reverse String

- **LeetCode Problem:** [344. Reverse String](https://leetcode.com/problems/reverse-string/)
- **Difficulty:** Easy
- **Topics:** Two Pointers, String

---

## Problem Description

Write a function that reverses a string. The input string is given as an array of characters `s`.

You must do this by modifying the input array **in-place** with `O(1)` extra memory.

### Examples

#### Example 1
**Input:**
```text
s = ["h","e","l","l","o"]
```

**Output:**
```text
["o","l","l","e","h"]
```

#### Example 2
**Input:**
```text
s = ["H","a","n","n","a","h"]
```

**Output:**
```text
["h","a","n","n","a","H"]
```

### Constraints

- `1 <= s.length <= 10⁵`
- `s[i]` is a printable ascii character.

---

## Solution (Python Slicing)

### Idea

Python slice notation `s[::-1]` reverses the list by stepping backwards from the end to the beginning with a step of `-1`.

### Python Code

```python
class Solution(object):
    def reverseString(self, s):
        rev=s[::-1]
        return rev
```

### Step-by-Step Explanation

#### 1. Reverse Using Slicing
```python
rev=s[::-1]
```
Creates a reversed copy of the list `s` by iterating from the last index to index `0` (`step = -1`).

#### 2. Return Reversed List
```python
return rev
```
Returns the newly created reversed list `rev`.

---

### Dry Run

#### Example 1: `s = ["h","e","l","l","o"]`
- `s[::-1]` reads characters in reverse order: `"o"`, `"l"`, `"l"`, `"e"`, `"h"`.
- `rev = ["o","l","l","e","h"]`
- **Output:** `["o","l","l","e","h"]`

#### Example 2: `s = ["H","a","n","n","a","h"]`
- `s[::-1]` produces `["h","a","n","n","a","H"]`.
- **Output:** `["h","a","n","n","a","H"]`

---

### Complexity Analysis

- **Time Complexity:** `O(n)`
  - Slicing copies all `n` characters in reverse order.
- **Space Complexity:** `O(n)`
  - `s[::-1]` allocates a new list of size `n` rather than modifying `s` in-place.

### Note on In-Place Constraint

- Problem 344 requires modifying `s` **in-place** with **`O(1)` extra memory** (the caller checks `s` directly and ignores the return value).
- `rev = s[::-1]` does **not** mutate `s` in-place and uses `O(n)` extra space. For strict in-place reversal in interviews or on LeetCode, use the **two-pointer swap** approach or `s.reverse()` (`O(n)` time, `O(1)` extra space).

---

## Key Learnings

- Python slicing (`s[::-1]`) is a concise way to reverse a sequence, though it creates a new list (`O(n)` space).
- Always check whether a problem requires **in-place modification** versus returning a new array/list.

---

## Conclusion

This solution reverses the character list concisely using Python slicing `s[::-1]` in **`O(n)` time** and **`O(n)` space**. For meeting the strict in-place `O(1)` extra-memory requirement, a two-pointer swap approach should be used instead.
