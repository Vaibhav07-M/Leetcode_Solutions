# 319. Bulb Switcher

**Difficulty:** `Medium`  
**Tags:** `Math`, `Brainteaser`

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

[LeetCode — 319. Bulb Switcher](https://leetcode.com/problems/bulb-switcher/)

---

## Problem Summary

There are n bulbs that are initially off. You first turn on all the bulbs, then you turn off every second bulb.  
On the third round, you toggle every third bulb (turning on if it's off or turning off if it's on). For the ith round, you toggle every i bulb. For the nth round, you only toggle the last bulb.

---

## Examples

### Example 1
**Input:** `n = 3`  
**Output:** `1`  
**Explanation:**
- At first, the three bulbs are [off, off, off].
- After the first round, the three bulbs are [on, on, on].
- After the second round, the three bulbs are [on, off, on].
- After the third round, the three bulbs are [on, off, off].
- So you should return 1 because there is only one bulb is on.

### Example 2
**Input:** `n = 0`  
**Output:** `0`  

### Example 3
**Input:** `n = 1`  
**Output:** `1`  

---

## Intuition

The problem revolves around math, brainteaser. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
| **Space** | `O(1)` — only a few variables |

---

## Code (C++)

```cpp
class Solution {
public:
    int bulbSwitch(int n) {
        return sqrt(n); //explained in my video link above
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Math, Brainteaser patterns often reduce an apparently complex problem to a few simple rules.
