---
layout: page
title: "Climbing Stairs — #70"
---

# Climbing Stairs — #70

[← Dynamic Programming](../) | [← Home](../../)

**Difficulty:** 🟢 Easy
**Topic:** Dynamic Programming
**Pattern:** Fibonacci / DP

---

## Problem

You are climbing a staircase with `n` steps. Each time you can climb 1 or 2 steps. How many distinct ways can you reach the top?

**Example:**
```
Input:  n = 4
Output: 5
```

---

## Approach

`dp[i]` = number of ways to reach step `i`. To reach step `i`, you either came from step `i-1` (1 step) or step `i-2` (2 steps). So `dp[i] = dp[i-1] + dp[i-2]` — exactly Fibonacci.

Optimize to O(1) space by only keeping the last two values.

---

## Solution

```python
def climbStairs(n):
    if n <= 2:
        return n
    prev, curr = 1, 2
    for _ in range(3, n + 1):
        prev, curr = curr, prev + curr
    return curr
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) |
| **Space** | O(1) |

---

## Key Takeaway

> Many DP problems reduce to Fibonacci. If `dp[i]` only depends on the previous two values, you don't need a full array — just two variables.
