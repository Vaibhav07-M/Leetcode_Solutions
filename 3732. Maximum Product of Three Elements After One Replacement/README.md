# 3732. Maximum Product of Three Elements After One Replacement

**Difficulty:** `Medium`  
**Tags:** `Array`, `Math`, `Greedy`, `Sorting`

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

[LeetCode — 3732. Maximum Product of Three Elements After One Replacement](https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement/)

---

## Problem Summary

The problem requires finding the maximum product of three distinct elements in an integer array after replacing exactly one element with any value between -10^5 and 10^5. The solution involves identifying the two largest absolute values in the array and replacing the third element to maximize the product.

---

## Examples

_No examples provided._

---

## Intuition

To maximize the product, we should use the two largest absolute values from the original array and replace the third element with the maximum possible value (10^5). This ensures the product is as large as possible, as the sign of the replacement can be chosen to match the signs of the other two elements for a positive product.

---

## Approach

1. Iterate through the array to find the maximum absolute value (maxEl) and the second maximum absolute value (secondMaxEl).
2. Calculate the maximum product by multiplying the two found absolute values with the maximum allowed replacement value (10^5).
3. Return the resulting product as the maximum achievable value.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The algorithm consists of a single loop that iterates through the array to find the maximum and second maximum absolute values, which is a linear operation. |
| **Space** | `O(1)` — The solution uses only a few integer variables to store the maximum values, requiring constant space regardless of the input size. |

---

## Code (C++)

```cpp
class Solution {
public:
    long long maxProduct(vector<int>& nums) {
        int maxEl       = INT_MIN;
        int secondMaxEl = INT_MIN;

        for(int i = 0; i < nums.size(); i++) {
            if(abs(nums[i]) > maxEl) {
                secondMaxEl = maxEl;
                maxEl       = abs(nums[i]);
            } else if(abs(nums[i]) > secondMaxEl) {
                secondMaxEl = abs(nums[i]);
            }
        }

        return 1LL* maxEl * secondMaxEl * 1e5;
    }
};
```

---

## Key Takeaways

- The key to maximizing the product is to utilize the largest available magnitudes and ensure the signs are compatible.
- The replacement strategy effectively turns the problem into a selection of the top two elements and a fixed maximum value.
