---
layout: page
title: "Two Sum — #1"
---

# Two Sum — #1

[← Arrays](../) | [← Home](../../)

**Difficulty:** 🟢 Easy
**Topic:** Arrays
**Pattern:** Hash Map

---

## Problem

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`. Each input has exactly one solution and you may not use the same element twice.

**Example:**
```
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
```

---

## Approach

Use a hash map to store each number and its index as we iterate. For every number, check if its complement (`target - num`) already exists in the map. If yes, we found our pair.

This avoids the brute-force O(n²) nested loop and solves it in a single pass.

---

## Solution

```python
def twoSum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) — single pass through the array |
| **Space** | O(n) — hash map stores up to n elements |

---

## Key Takeaway

> Whenever you need to find a pair that satisfies a condition, reach for a **Hash Map** first. It trades space for time.

---

## Related Problems

- [#167 Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) — sorted array variant, use two pointers
- [#15 3Sum](https://leetcode.com/problems/3sum/) — extend this idea to three numbers
