# 2060. Check if an Original String Exists Given Two Encoded Strings

**Difficulty:** `Hard`  
**Tags:** `String`, `Dynamic Programming`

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

[LeetCode — 2060. Check if an Original String Exists Given Two Encoded Strings](https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings/)

---

## Problem Summary

An original string, consisting of lowercase English letters, can be encoded by the following steps:  
- Arbitrarily split it into a sequence of some number of non-empty substrings.

---

## Examples

### Example 1
**Input:** `s1 = "internationalization", s2 = "i18n"`  
**Output:** `true`  
**Explanation:**
- It is possible that "internationalization" was the original string.
- "internationalization"
- > Split:       ["internationalization"]
- > Do not replace any element
- > Concatenate:  "internationalization", which is s1.
- "internationalization"
- > Split:       ["i", "nternationalizatio", "n"]
- > Replace:     ["i", "18",                 "n"]
- > Concatenate:  "i18n", which is s2

### Example 2
**Input:** `s1 = "l123e", s2 = "44"`  
**Output:** `true`  
**Explanation:**
- It is possible that "leetcode" was the original string.
- "leetcode"
- > Split:      ["l", "e", "et", "cod", "e"]
- > Replace:    ["l", "1", "2",  "3",   "e"]
- > Concatenate: "l123e", which is s1.
- "leetcode"
- > Split:      ["leet", "code"]
- > Replace:    ["4",    "4"]
- > Concatenate: "44", which is s2.

### Example 3
**Input:** `s1 = "a5b", s2 = "c5b"`  
**Output:** `false`  
**Explanation:**
- It is impossible.
- The original string encoded as s1 must start with the letter 'a'.
- The original string encoded as s2 must start with the letter 'c'.

---

## Intuition

The problem revolves around string, dynamic programming. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

---

## Approach

1. Translate the problem rules into the exact operations shown in the accepted code below.
2. Handle the edge cases implied by the constraints.
3. Return the result required by the problem statement.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — each element/state processed once |
| **Space** | `O(n)` — extra storage proportional to input |

---

## Code (C++)

```cpp
class Solution {
public:
    int memo[41][41][1999];

    bool solve(int i, int j, int diff, string &s1, string &s2) {
        // Base case: both strings fully processed
        if (i == s1.length() && j == s2.length()) {
            return diff == 0;
        }

        // Memoization (offset diff by 999 to avoid negative index)
        if (memo[i][j][diff + 999] != -1) {
            return memo[i][j][diff + 999];
        }

        // Case: Digits in s1
        if (i < s1.length() && isdigit(s1[i])) {
            int num = 0;
            for (int k = i; k < s1.length() && k < i + 3 && isdigit(s1[k]); k++) {
                num = num * 10 + (s1[k] - '0');
                if (solve(k + 1, j, diff + num, s1, s2)) {
                    return memo[i][j][diff + 999] = true;
                }
            }
        }

        // Case: Digits in s2
        if (j < s2.length() && isdigit(s2[j])) {
            int num = 0;
            for (int k = j; k < s2.length() && k < j + 3 && isdigit(s2[k]); k++) {
                num = num * 10 + (s2[k] - '0');
                if (solve(i, k + 1, diff - num, s1, s2)) {
                    return memo[i][j][diff + 999] = true;
                }
            }
        }

        // Case: s1 has extra unmatched characters, consume a letter from s2
        if (diff > 0 && j < s2.length() && isalpha(s2[j])) {
            if (solve(i, j + 1, diff - 1, s1, s2)) {
                return memo[i][j][diff + 999] = true;
            }
        }

        // Case: s2 has extra unmatched characters, consume a letter from s1
        if (diff < 0 && i < s1.length() && isalpha(s1[i])) {
            if (solve(i + 1, j, diff + 1, s1, s2)) {
                return memo[i][j][diff + 999] = true;
            }
        }

        // Case: Both sides balanced, letters must match
        if (diff == 0 && i < s1.length() && j < s2.length() && s1[i] == s2[j]) {
            if (solve(i + 1, j + 1, diff, s1, s2)) {
                return memo[i][j][diff + 999] = true;
            }
        }

        return memo[i][j][diff + 999] = false;
    }

    bool possiblyEquals(string s1, string s2) {
        memset(memo, -1, sizeof(memo));
        return solve(0, 0, 0, s1, s2);
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- String, Dynamic Programming patterns often reduce an apparently complex problem to a few simple rules.
