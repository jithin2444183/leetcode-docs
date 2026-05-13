---
layout: page
title: Dynamic Programming
---

# Dynamic Programming

[← Home](../)

Problems where the solution can be broken into overlapping subproblems with optimal substructure.

---

## Problems

| # | Problem | Difficulty | Pattern |
|---|---------|:----------:|---------|
| 70 | [Climbing Stairs](./climbing-stairs) | 🟢 Easy | DP / Fibonacci |
| 322 | [Coin Change](./coin-change) | 🟡 Medium | DP / BFS |

---

## DP Thinking Framework

1. **Define the subproblem** — what does `dp[i]` represent?
2. **Find the recurrence** — how does `dp[i]` relate to smaller subproblems?
3. **Set base cases** — what are the smallest known values?
4. **Decide order** — bottom-up (tabulation) or top-down (memoization)?
