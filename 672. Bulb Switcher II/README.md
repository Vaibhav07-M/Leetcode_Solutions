# 672. Bulb Switcher II

**Difficulty:** `Medium`  
**Tags:** `Math`, `Bit Manipulation`, `Depth-First Search`, `Breadth-First Search`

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

[LeetCode — 672. Bulb Switcher II](https://leetcode.com/problems/bulb-switcher-ii/)

---

## Problem Summary

There is a room with n bulbs labeled from 1 to n that all are turned on initially, and four buttons on the wall. Each of the four buttons has a different functionality where:  
- Button 1: Flips the status of all the bulbs.

---

## Examples

### Example 1
**Input:** `n = 1, presses = 1`  
**Output:** `2`  
**Explanation:**
- Status can be:
- [off] by pressing button 1
- [on] by pressing button 2

### Example 2
**Input:** `n = 2, presses = 1`  
**Output:** `3`  
**Explanation:**
- Status can be:
- [off, off] by pressing button 1
- [on, off] by pressing button 2
- [off, on] by pressing button 3

### Example 3
**Input:** `n = 3, presses = 1`  
**Output:** `4`  
**Explanation:**
- Status can be:
- [off, off, off] by pressing button 1
- [on, off, on] by pressing button 2
- [off, on, off] by pressing button 3
- [off, on, on] by pressing button 4

---

## Intuition

The problem revolves around math, bit manipulation, depth-first search, breadth-first search. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
  int flipLights(int n, int m) {
    n = min(n, 3);

    if (m == 0)
      return 1;
    if (m == 1)
      return vector{2, 3, 4}[n - 1];
    if (m == 2)
      return vector{2, 4, 7}[n - 1];

    return pow(2, n);
  }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Math, Bit Manipulation, Depth-First Search, Breadth-First Search patterns often reduce an apparently complex problem to a few simple rules.
