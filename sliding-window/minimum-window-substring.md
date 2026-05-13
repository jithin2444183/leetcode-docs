---
layout: page
title: "Minimum Window Substring — #76"
---

# Minimum Window Substring — #76

[← Sliding Window](../) | [← Home](../../)

**Difficulty:** 🔴 Hard
**Topic:** Sliding Window
**Pattern:** Variable Sliding Window + Frequency Map

---

## Problem

Given strings `s` and `t`, return the minimum window substring of `s` that contains all characters of `t`. Return `""` if no such window exists.

**Example:**
```
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

---

## Approach

Use two frequency maps — one for `t` and one for the current window. Expand the right pointer to include characters. Once all characters of `t` are covered, try to shrink from the left to minimize the window. Track the smallest valid window found.

---

## Solution

```python
from collections import Counter

def minWindow(s, t):
    need = Counter(t)
    have = {}
    formed = 0
    required = len(need)
    left = 0
    best = (float('inf'), 0, 0)  # (length, left, right)

    for right, char in enumerate(s):
        have[char] = have.get(char, 0) + 1
        if char in need and have[char] == need[char]:
            formed += 1

        while formed == required:
            if right - left + 1 < best[0]:
                best = (right - left + 1, left, right)
            have[s[left]] -= 1
            if s[left] in need and have[s[left]] < need[s[left]]:
                formed -= 1
            left += 1

    return s[best[1]:best[2]+1] if best[0] != float('inf') else ""
```

---

## Complexity

| | |
|--|--|
| **Time** | O(s + t) — each pointer moves at most n times |
| **Space** | O(s + t) — two frequency maps |

---

## Key Takeaway

> The hardest part of sliding window problems is knowing **when to shrink**. Here: shrink when the window is valid, expand when it's not. Track `formed` vs `required` to know which state you're in.
