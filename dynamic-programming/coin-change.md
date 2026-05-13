---
layout: page
title: "Coin Change — #322"
---

# Coin Change — #322

[← Dynamic Programming](../) | [← Home](../../)

**Difficulty:** 🟡 Medium
**Topic:** Dynamic Programming
**Pattern:** DP / BFS

---

## Problem

Given coin denominations and a total `amount`, return the fewest coins needed to make up that amount. Return `-1` if it's not possible.

**Example:**
```
Input:  coins = [1, 5, 10], amount = 11
Output: 2   (10 + 1)
```

---

## Approach

Build a `dp` array where `dp[i]` = minimum coins to make amount `i`. For every amount from 1 to `amount`, try each coin and take the minimum.

---

## Solution

```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

---

## Complexity

| | |
|--|--|
| **Time** | O(amount × coins) |
| **Space** | O(amount) |

---

## Key Takeaway

> Classic unbounded knapsack pattern. Initialize with `inf`, set `dp[0] = 0` as the base, and build up. If the answer is still `inf`, return -1.
