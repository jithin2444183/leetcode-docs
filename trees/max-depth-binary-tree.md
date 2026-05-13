---
layout: page
title: "Max Depth of Binary Tree — #104"
---

# Max Depth of Binary Tree — #104

[← Trees](../) | [← Home](../../)

**Difficulty:** 🟢 Easy
**Topic:** Trees
**Pattern:** DFS / Recursion

---

## Problem

Given the root of a binary tree, return its maximum depth (number of nodes along the longest root-to-leaf path).

**Example:**
```
    3
   / \
  9  20
    /  \
   15   7

Output: 3
```

---

## Solution

```python
def maxDepth(root):
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) — visit every node |
| **Space** | O(h) — h is tree height (O(log n) balanced, O(n) skewed) |

---

## Key Takeaway

> Most tree problems have a clean 3-line recursive solution: handle the base case (null), recurse on left and right, combine results.
