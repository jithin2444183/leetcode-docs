---
layout: page
title: "Best Time to Buy and Sell Stock — #121"
---

# Best Time to Buy and Sell Stock — #121

[← Arrays](../) | [← Home](../../)

**Difficulty:** 🟢 Easy
**Topic:** Arrays
**Pattern:** Sliding Window / Greedy

---

## Problem

Given an array `prices` where `prices[i]` is the price on day `i`, return the maximum profit by choosing a single buy day and a later sell day. Return `0` if no profit is possible.

**Example:**
```
Input:  prices = [7, 1, 5, 3, 6, 4]
Output: 5   (buy at 1, sell at 6)
```

---

## Approach

Track the minimum price seen so far and the maximum profit at each step. For every price, calculate profit if sold today (`price - min_price`) and update max profit.

No need for two loops — one pass is enough.

---

## Solution

```python
def maxProfit(prices):
    min_price = float('inf')
    max_profit = 0

    for price in prices:
        if price < min_price:
            min_price = price
        elif price - min_price > max_profit:
            max_profit = price - min_price

    return max_profit
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) — single pass |
| **Space** | O(1) — only two variables |

---

## Key Takeaway

> When you need to find the best "buy low, sell high" moment, track the **running minimum** and compute profit at each step. No need to look back.

---

## Related Problems

- [#122 Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) — multiple transactions allowed
