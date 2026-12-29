# 3894. Traffic Signal Color

**Difficulty:** `Easy`  
**Tags:** `Math`, `String`, `Simulation`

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

[LeetCode — 3894. Traffic Signal Color](https://leetcode.com/problems/traffic-signal-color/)

---

## Problem Summary

You are given an integer timer representing the remaining time (in seconds) on a traffic signal.  
The signal follows these rules:

---

## Examples

_No examples provided._

---

## Intuition

The problem revolves around math, string, simulation. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
    string trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        if (timer == 30) {
            return "Orange";
        }
        if (timer > 30 && timer <= 90) {
            return "Red";
        }
        return "Invalid";
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Math, String, Simulation patterns often reduce an apparently complex problem to a few simple rules.
