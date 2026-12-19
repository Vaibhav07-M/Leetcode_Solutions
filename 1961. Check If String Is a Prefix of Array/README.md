# 1961. Check If String Is a Prefix of Array

**Difficulty:** `Easy`  
**Tags:** `Array`, `Two Pointers`, `String`

---

## Table of Contents
- [Problem Link](#problem-link)
- [Problem Summary](#problem-summary)
- [Examples](#examples)
- [Intuition](#intuition)
- [Approach](#approach)
- [Complexity](#complexity)
- [Code (C++)](#code-c)
- [Key Takeaways](#key-takeaways)

---

## Problem Link

[LeetCode — 1961. Check If String Is a Prefix of Array](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/)

---

## Problem Summary

Given a string s and an array of strings words, determine whether s is a prefix string of words.  
A string s is a prefix string of words if s can be made by concatenating the first k strings in words for some positive k no larger than words.length.

---

## Examples

### Example 1
**Input:** `s = "iloveleetcode", words = ["i","love","leetcode","apples"]`  
**Output:** `true`  
**Explanation:**
- s can be made by concatenating "i", "love", and "leetcode" together.

### Example 2
**Input:** `s = "iloveleetcode", words = ["apples","i","love","leetcode"]`  
**Output:** `false`  
**Explanation:**
- It is impossible to make s using a prefix of arr.

---

## Intuition

The problem revolves around array, two pointers, string. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

---

## Approach

1. Translate the problem rules into the exact operations shown in the accepted code below.
2. Handle the edge cases implied by the constraints.
3. Return the result required by the problem statement.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n^2)` — nested iteration |
| **Space** | `O(n)` — extra storage proportional to input |

---

## Code (C++)

```cpp
class Solution {
public:
    bool isPrefixString(string s, vector<string>& words) {
        int n = s.length();

        int i = 0;

        for (string& word : words) {
            for (char ch : word) {
                if (i < n && ch == s[i]) {
                    i++;
                } else {
                    return false;
                }
            }
            
            if (i == n) {
                return true;
            }
        }

        return false;
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Two Pointers, String patterns often reduce an apparently complex problem to a few simple rules.
