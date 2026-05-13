---
layout: page
title: "Product of Array Except Self — #238"
---

# Product of Array Except Self — #238

[← Arrays](../) | [← Home](../../)

**Difficulty:** 🟡 Medium
**Topic:** Arrays
**Pattern:** Prefix Sum

---

## Problem

Given an integer array `nums`, return an array `answer` where `answer[i]` is the product of all elements except `nums[i]`. Must run in O(n) without using division.

**Example:**
```
Input:  nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

---

## Approach

Build the result in two passes:
1. **Left pass** — for each index, store the product of all elements to its left
2. **Right pass** — multiply each index by the product of all elements to its right

No division needed, no extra array for the right pass.

---

## Solution

```python
def productExceptSelf(nums):
    n = len(nums)
    result = [1] * n

    # Left pass: result[i] = product of nums[0..i-1]
    prefix = 1
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]

    # Right pass: multiply by product of nums[i+1..n-1]
    suffix = 1
    for i in range(n - 1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]

    return result
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) — two passes |
| **Space** | O(1) — output array doesn't count |

---

## Key Takeaway

> When division is off the table, think **prefix and suffix products**. Build from the left, then multiply from the right in a second pass.

---

## Related Problems

- [#42 Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) — similar left/right pass idea
