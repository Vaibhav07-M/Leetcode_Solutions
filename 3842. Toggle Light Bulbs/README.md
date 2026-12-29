# 3842. Toggle Light Bulbs

**Difficulty:** `Easy`  
**Tags:** `Array`, `Hash Table`, `Sorting`, `Simulation`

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

[LeetCode — 3842. Toggle Light Bulbs](https://leetcode.com/problems/toggle-light-bulbs/)

---

## Problem Summary

You are given an array bulbs of integers between 1 and 100.  
There are 100 light bulbs numbered from 1 to 100. All of them are switched off initially.

---

## Examples

_No examples provided._

---

## Intuition

The problem revolves around array, hash table, sorting, simulation. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        vector<int> st(101, 0);
        for (int x : bulbs) {
            st[x] ^= 1;
        }
        vector<int> ans;
        for (int i = 0; i < 101; ++i) {
            if (st[i]) {
                ans.push_back(i);
            }
        }
        return ans;
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Hash Table, Sorting, Simulation patterns often reduce an apparently complex problem to a few simple rules.
