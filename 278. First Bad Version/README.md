# 278. First Bad Version

**Difficulty:** `Easy`  
**Tags:** `Binary Search`, `Interactive`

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

[LeetCode — 278. First Bad Version](https://leetcode.com/problems/first-bad-version/)

---

## Problem Summary

Given n versions numbered 1 to n, determine the smallest version that is bad. The isBadVersion API returns true for a bad version and false otherwise, and all versions after the first bad one are also bad. The goal is to find the first bad version while minimizing API calls.

---

## Examples

### Example 1
**Input:** `n = 5, bad = 4`  
**Output:** `4`  
**Explanation:**
- call isBadVersion(3) -> false
- call isBadVersion(5) -> true
- call isBadVersion(4) -> true
- Then 4 is the first bad version.

### Example 2
**Input:** `n = 1, bad = 1`  
**Output:** `1`  

---

## Intuition

The predicate is monotonic: once a version is bad, all larger versions are bad. This allows binary search to locate the transition point efficiently, as the search space can be halved each step based on the API response.

---

## Approach

1. Initialize low to 1, high to n, and result to -1
2. While low is less than or equal to high, compute mid as low plus half of high minus low to avoid overflow
3. If isBadVersion(mid) returns true, set result to mid and move high to mid minus 1 to search the left half
4. Otherwise, move low to mid plus 1 to search the right half
5. When the loop ends, return result which holds the first bad version

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(log n)` — Each iteration reduces the search interval by roughly half, so the number of iterations grows logarithmically with n. |
| **Space** | `O(1)` — Only a constant number of integer variables (low, high, mid, result) are used regardless of n. |

---

## Code (C++)

```cpp
// The API isBadVersion is defined for you.
// bool isBadVersion(int version);

class Solution {
public:
    int firstBadVersion(int n) {
        int l = 1, h = n;
        int result = -1;

        while(l <= h) {
            int mid = l + (h-l)/2; //avoiding overflow for large inputs

            if(isBadVersion(mid)) {
                result = mid;
                h = mid-1;
            } else {
                l = mid+1;
            }
        }
        return result;
    }
};
```

---

## Key Takeaways

- Binary search works on a monotonic predicate, enabling O(log n) discovery of the first true value
- Using low + (high - low) / 2 prevents integer overflow for large n
- The algorithm updates the upper bound when a bad version is found, preserving the smallest candidate
- Minimal API calls are achieved by halving the search space each step
