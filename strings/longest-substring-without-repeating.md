---
layout: page
title: "Longest Substring Without Repeating Characters — #3"
---

# Longest Substring Without Repeating Characters — #3

[← Strings](../) | [← Home](../../)

**Difficulty:** 🟡 Medium
**Topic:** Strings
**Pattern:** Sliding Window

---

## Problem

Given a string `s`, find the length of the longest substring without duplicate characters.

**Example:**
```
Input:  s = "abcabcbb"
Output: 3   ("abc")
```

---

## Approach

Use a sliding window with a hash set. Expand the right pointer to include new characters. When a duplicate is found, shrink from the left until the duplicate is removed. Track the max window size throughout.

---

## Solution

```python
def lengthOfLongestSubstring(s):
    seen = set()
    left = 0
    max_len = 0

    for right in range(len(s)):
        while s[right] in seen:
            seen.remove(s[left])
            left += 1
        seen.add(s[right])
        max_len = max(max_len, right - left + 1)

    return max_len
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) — each character added/removed at most once |
| **Space** | O(min(n, m)) — m is the character set size |

---

## Key Takeaway

> Variable-size sliding window: **expand right freely, shrink left when the constraint breaks**. A set tracks what's currently inside the window.

---

## Related Problems

- [#76 Minimum Window Substring](../../sliding-window/minimum-window-substring) — harder variant with target characters
