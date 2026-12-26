# How Many Numbers Are Smaller Than the Current Number

- **LeetCode Problem:** [1365. How Many Numbers Are Smaller Than the Current Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/)
- **Difficulty:** Easy
- **Topics:** Array, Sorting, Hash Map, Brute Force

---

## Problem Description

Given an array `nums`, for each element `nums[i]`, find the number of elements in the array that are **strictly smaller** than it.

In other words, for every element, count how many numbers are smaller than the current number and return the result as an array.

### Example

**Input:**
```text
nums = [8, 1, 2, 2, 3]
```

**Output:**
```text
[4, 0, 1, 1, 3]
```

**Explanation:**
- `8` has `4` smaller numbers: `1, 2, 2, 3`.
- `1` has `0` smaller numbers.
- `2` has `1` smaller number: `1`.
- `2` has `1` smaller number: `1`.
- `3` has `3` smaller numbers: `1, 2, 2`.

---

## Approach 1: Optimal Solution (Sorting + HashMap)

### Idea

Instead of comparing every element with every other element, we can optimize the solution using sorting and a HashMap (Python Dictionary).

The main observation is:

> In a sorted array, the **first occurrence index** of an element represents the count of numbers smaller than that element.

### Python Code

```python
class Solution(object):
    def smallerNumbersThanCurrent(self, nums):
        sorted_nums = sorted(nums)
        mp = {}

        for i in range(len(sorted_nums)):
            if sorted_nums[i] not in mp:
                mp[sorted_nums[i]] = i

        ans = []
        for num in nums:
            ans.append(mp[num])

        return ans
```

### Step-by-Step Explanation

1. **Sorting:** Create a sorted copy of the original array using `sorted(nums)`.
2. **Dictionary Creation:** Create an empty dictionary to store each unique number and its first occurrence index.
3. **Store First Occurrence:** Traverse the sorted array and store the index of each number only if it is not already present in the dictionary.
4. **Handle Duplicates:** The `if` condition ensures that duplicate elements do not overwrite their first occurrence index.
5. **Generate Answer:** Traverse the original array and retrieve the corresponding index from the dictionary.
6. **Return Result:** Return the final answer list.

### Dry Run

**Input:**
```text
nums = [8, 1, 2, 2, 3]
```

**Sorted Array:**
```text
[1, 2, 2, 3, 8]
```

**Dictionary:**
```python
{1: 0, 2: 1, 3: 3, 8: 4}
```

**Final Output:**
```text
[4, 0, 1, 1, 3]
```

### Complexity Analysis

- **Time Complexity:** `O(n log n)`
  - Sorting takes `O(n log n)`.
  - Dictionary creation takes `O(n)` average.
  - Answer generation takes `O(n)` average.
- **Space Complexity:** `O(n)`
  - Sorted array, dictionary, and answer array require additional space.

---

## Approach 2: Brute Force

### Idea

This approach compares every element of the array with every other element.

For each element, a counter is initialized to zero and the entire array is traversed. Whenever a number smaller than the current element is found, the counter is incremented.

After completing the inner loop, the count is appended to the result list.

This process is repeated for every element in the original array.

### Python Code

```python
class Solution(object):
    def smallerNumbersThanCurrent(self, nums):
        res = []
        for i in range(len(nums)):
            count = 0
            for j in range(len(nums)):
                if nums[i] > nums[j]:
                    count += 1
            res.append(count)
        return res
```

### Step-by-Step Explanation

#### 1. Initialize Result List
```python
res = []
```
Create an empty list to store the final counts for each element.

#### 2. Outer Loop
```python
for i in range(len(nums)):
```
The outer loop selects each element of the array one by one.

#### 3. Initialize Counter
```python
count = 0
```
For every new element, initialize the counter to zero because we need to calculate its smaller elements independently.

#### 4. Inner Loop
```python
for j in range(len(nums)):
```
The inner loop traverses the entire array to compare the current element with every other element.

#### 5. Comparison
```python
if nums[i] > nums[j]:
```
Check whether the current element is greater than the element at index `j`.

If the condition is true, it means `nums[j]` is strictly smaller than `nums[i]`.

#### 6. Increment Counter
```python
count += 1
```
Increase the counter whenever a smaller element is found.

#### 7. Store Result
```python
res.append(count)
```
After checking the entire array, append the total count to the result list.

#### 8. Return Result
```python
return res
```
Return the final list containing the number of smaller elements for every position.

### Dry Run

**Input:**
```text
nums = [8, 1, 2, 2, 3]
```

| Current Element | Smaller Elements | Count |
| :---: | :---: | :---: |
| 8 | 1, 2, 2, 3 | 4 |
| 1 | None | 0 |
| 2 | 1 | 1 |
| 2 | 1 | 1 |
| 3 | 1, 2, 2 | 3 |

**Output:**
```text
[4, 0, 1, 1, 3]
```

### Complexity Analysis

- **Time Complexity:** `O(n²)`
  - The outer loop runs `n` times.
  - For every iteration of the outer loop, the inner loop also runs `n` times.
  - Therefore, total comparisons are: `n × n = n²`.
  - Hence, the time complexity is `O(n²)`.
- **Space Complexity:** `O(n)`
  - The `res` list stores one result for every element.
  - The `count` variable uses constant space.
  - Therefore, auxiliary space complexity is `O(n)`.

### Disadvantages of Brute Force

- **Poor Time Complexity (`O(n²)`):** Due to nested loops, the number of operations grows quadratically with input size.
- **Unnecessary Repeated Comparisons:** Every element is compared against the entire array again, including itself and duplicate values.
- **Does Not Scale Well:** For large inputs, execution time becomes significantly slower compared to the `O(n log n)` sorting + HashMap approach and can lead to Time Limit Exceeded (TLE).
- **Not Preferred in Interviews:** While easy to think of, interviewers generally expect an optimized approach beyond nested loops.

---

## Comparison: Brute Force vs Optimal

| Parameter | Brute Force | Optimal |
| :--- | :--- | :--- |
| **Technique** | Nested Loops | Sorting + HashMap |
| **Time Complexity** | `O(n²)` | `O(n log n)` |
| **Space Complexity** | `O(n)` | `O(n)` |
| **Comparisons** | Every element with every element | No nested comparisons |
| **Performance** | Slower for large arrays | Faster for large arrays |

---

## Key Learnings

- Learned how nested loops can solve array comparison problems.
- Understood how `O(n²)` complexity arises from two nested loops.
- Learned how sorting can help reduce unnecessary comparisons.
- Understood how a HashMap (Dictionary) can store useful index information.
- Learned how handling duplicate elements correctly is important when finding first occurrences.

---

## Conclusion

Both approaches solve the problem correctly, but the **Brute Force** approach uses nested loops (`O(n²)` time complexity), which makes it inefficient for large arrays.

The **Sorting + HashMap** approach optimizes the solution to `O(n log n)` time complexity by avoiding redundant comparisons.

This problem highlights why moving beyond brute force using sorting and hashing techniques is important for better performance and scalability.
