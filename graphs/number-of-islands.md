---
layout: page
title: "Number of Islands — #200"
---

# Number of Islands — #200

[← Graphs](../) | [← Home](../../)

**Difficulty:** 🟡 Medium
**Topic:** Graphs
**Pattern:** BFS / DFS (flood fill)

---

## Problem

Given a 2D grid of `'1'` (land) and `'0'` (water), return the number of islands. An island is surrounded by water and formed by connecting adjacent lands horizontally or vertically.

**Example:**
```
Input:
  11110
  11010
  11000
  00000
Output: 1
```

---

## Approach

Iterate every cell. When a `'1'` is found, increment the island count and run DFS to mark all connected land as visited (change to `'0'`). This "sinks" the island so it's not counted again.

---

## Solution

```python
def numIslands(grid):
    if not grid:
        return 0

    count = 0

    def dfs(r, c):
        if r < 0 or r >= len(grid) or c < 0 or c >= len(grid[0]):
            return
        if grid[r][c] != '1':
            return
        grid[r][c] = '0'  # mark visited
        dfs(r+1, c)
        dfs(r-1, c)
        dfs(r, c+1)
        dfs(r, c-1)

    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == '1':
                count += 1
                dfs(r, c)

    return count
```

---

## Complexity

| | |
|--|--|
| **Time** | O(m × n) — every cell visited once |
| **Space** | O(m × n) — recursion stack in worst case |

---

## Key Takeaway

> Grid problems with connected components = DFS/BFS flood fill. Mutate the grid to mark visited, or use a `visited` set if you can't modify input.
