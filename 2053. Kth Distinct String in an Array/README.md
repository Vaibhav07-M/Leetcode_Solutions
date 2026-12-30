# 2053. Kth Distinct String in an Array

**Difficulty:** `Easy`  
**Tags:** `Array`, `Hash Table`, `String`, `Counting`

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

[LeetCode — 2053. Kth Distinct String in an Array](https://leetcode.com/problems/kth-distinct-string-in-an-array/)

---

## Problem Summary

Given an array of strings and an integer k, we must return the kth string that appears exactly once in the array while preserving the original order. If fewer than k distinct strings exist, return an empty string.

---

## Examples

### Example 1
**Input:** `arr = ["d","b","c","b","c","a"], k = 2`  
**Output:** `"a"`  
**Explanation:**
- The only distinct strings in arr are "d" and "a".
- "d" appears 1st, so it is the 1st distinct string.
- "a" appears 2nd, so it is the 2nd distinct string.
- Since k == 2, "a" is returned.

### Example 2
**Input:** `arr = ["aaa","aa","a"], k = 1`  
**Output:** `"aaa"`  
**Explanation:**
- All strings in arr are distinct, so the 1st string "aaa" is returned.

### Example 3
**Input:** `arr = ["a","b","a"], k = 3`  
**Output:** `""`  
**Explanation:**
- The only distinct string is "b". Since there are fewer than 3 distinct strings, we return an empty string "".

---

## Intuition

The key insight is that distinctness can be determined by counting frequencies, and the required order can be retrieved by scanning the array once after the counts are known.

---

## Approach

1. Count frequencies of each string using an unordered map
2. Iterate through the original array in order
3. For each string with frequency one, decrement k
4. When k reaches zero return the current string; otherwise return empty string after the loop

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — One pass to build the map and a second pass to locate the kth distinct string, each performing O(1) operations per element. |
| **Space** | `O(n)` — The hash map stores a count for each distinct string, which in the worst case is proportional to the number of elements. |

---

## Code (C++)

```cpp
class Solution {
public:
    string kthDistinct(vector<string>& arr, int k) {
        unordered_map<string, int> mp;

        for (string& str : arr) {
            mp[str]++;
        }

        for (string& str : arr) {

            if (mp[str] == 1) {
                k--;
            }

            if (k == 0) {
                return str;
            }
        }

        return "";
    }
};
```

---

## Key Takeaways

- Counting frequencies with a hash map enables O(1) lookups for distinctness checks.
- A single linear scan after counting preserves the original order required for the kth distinct element.
- The algorithm runs in O(n) time and O(n) extra space, which is optimal for this problem.
