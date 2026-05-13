---
layout: problem
title: "Contains Duplicate — #217"
difficulty: Easy
pattern: Hash Set
---

## Problem

Given an integer array `nums`, return `true` if any value appears at least twice in the array, and `false` if every element is distinct.

**Example:**

```
Input:  nums = [1, 2, 3, 1]
Output: true

Input:  nums = [1, 2, 3, 4]
Output: false
```

## Approach

A hash set gives us O(1) membership checks. Walk through the array once: if we see a number that's already in the set, we have a duplicate; otherwise add it and continue.

The one-line version (`len(set(nums)) != len(nums)`) is elegant but always materializes the full set — the explicit loop short-circuits as soon as it finds a duplicate.

## Solution

```python
def containsDuplicate(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

## Complexity

| | |
|--|--|
| **Time** | O(n) — single pass, O(1) lookups |
| **Space** | O(n) — set stores up to n elements |

## Key Takeaway

> When you need to know "have I seen this before?", a **hash set** is the right tool. Short-circuit early when possible instead of building the full set.

## Related Problems

- [#219 Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) — adds a distance constraint
- [#287 Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) — same idea, tighter constraints
