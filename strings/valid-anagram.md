---
layout: page
title: "Valid Anagram — #242"
---

# Valid Anagram — #242

[← Strings](../) | [← Home](../../)

**Difficulty:** 🟢 Easy
**Topic:** Strings
**Pattern:** Hash Map / Frequency Count

---

## Problem

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`.

**Example:**
```
Input:  s = "anagram", t = "nagaram"
Output: true
```

---

## Solution

```python
from collections import Counter

def isAnagram(s, t):
    return Counter(s) == Counter(t)
```

---

## Complexity

| | |
|--|--|
| **Time** | O(n) |
| **Space** | O(1) — at most 26 lowercase letters |

---

## Key Takeaway

> `Counter` is your best friend for frequency problems. Two strings are anagrams if and only if their character frequency maps are equal.
