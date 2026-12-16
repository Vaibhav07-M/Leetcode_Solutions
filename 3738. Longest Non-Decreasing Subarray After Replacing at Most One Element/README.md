# 3738. Longest Non-Decreasing Subarray After Replacing at Most One Element

**Difficulty:** `Medium`  
**Tags:** `Array`, `Dynamic Programming`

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

[LeetCode — 3738. Longest Non-Decreasing Subarray After Replacing at Most One Element](https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/)

---

## Problem Summary

You are given an integer array nums.  
You are allowed to replace at most one element in the array with any other integer value of your choice.

---

## Examples

_No examples provided._

---

## Intuition

The problem revolves around array, dynamic programming. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
    int longestSubarray(vector<int>& nums) {
        int n = nums.size();
        
        int prevSubarrayLen = 0;
        int i = 0;

        int result = 1;

        while(i < n) {
            int j = i;
            while(j+1 < n && nums[j] <= nums[j+1])
                j++;
            
            int len = j-i+1;

            //case-1 Increase by +1
            result = max(result, min(len+1, n));

            //Case 2 : explore merging
            if(i >= 2) {
                bool changeLeft = (nums[i-2] <= nums[i]);

                bool changeCurr = (i+1 < n) && (nums[i-1] <= nums[i+1]);


                if(changeLeft || changeCurr) {
                    result = max(result, prevSubarrayLen + len);
                }
            }

            prevSubarrayLen = len;
            i = j+1;
        }

        return result;
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Dynamic Programming patterns often reduce an apparently complex problem to a few simple rules.
