# 3872. Longest Arithmetic Sequence After Changing At Most One Element

**Difficulty:** `Medium`  
**Tags:** `Array`, `Enumeration`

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

[LeetCode — 3872. Longest Arithmetic Sequence After Changing At Most One Element](https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/)

---

## Problem Summary

The problem requires finding the longest arithmetic subarray in an integer array, allowing for the replacement of at most one element to create or extend an arithmetic sequence. The solution explores two main scenarios: extending existing arithmetic segments by one element and merging two adjacent segments by adjusting the middle value.

---

## Examples

_No examples provided._

---

## Intuition

The core insight is to identify potential arithmetic sequences and determine how they can be manipulated. The code first checks for existing sequences and attempts to extend them. It then looks for 'broken' sequences where two segments are separated by a single outlier, calculating the optimal adjustment to merge them into a longer sequence.

---

## Approach

1. Initialize a variable 'result' to store the maximum length found, starting with 3 (the minimum length for an arithmetic sequence).
2. Iterate through the array to find existing arithmetic segments. If a segment is found, attempt to extend it by one element (e.g., adding a number that fits the pattern) and update the result if this new length is greater.
3. Check for 'merge' opportunities where two arithmetic segments are separated by a single element. If the difference between the first and last elements of the gap is even, calculate the required adjustment to bridge the gap and determine the length of the resulting merged sequence.
4. Update the result with the maximum length found from either extending existing segments or merging separated segments.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The solution consists of two linear passes through the array (one for extending segments and one for merging), resulting in a total time complexity of O(n). |
| **Space** | `O(1)` — The algorithm uses only a few integer variables to store the current length and maximum result, requiring no additional data structures or memory proportional to the input size. |

---

## Code (C++)

```cpp
class Solution {
public:
    int longestArithmetic(vector<int>& nums) {
        int n = nums.size();
        int result = 3; //4 <= nums.length <= 10^5

        int len = 2;
		//Explore +1 cases in existing Aritthmeit subarrays
        for (int i = 2; i < n; i++) {
            if (nums[i] - nums[i - 1] == nums[i - 1] - nums[i - 2])
                len++;
            else
                len = 2;
            result = max(result, min(n, len + 1));
        }

		//Explore merge cases
        for (int i = 1; i + 1 < n; i++) {
            int gap = nums[i + 1] - nums[i - 1];
            if (gap % 2 != 0) 
                continue;

            int d = gap / 2;
            if (nums[i] - nums[i - 1] == d) 
                continue;

            int left = 1;
            for (int j = i - 1; j >= 1 && nums[j] - nums[j - 1] == d; j--)
                left++;

            int right = 1;
            for (int j = i + 1; j + 1 < n && nums[j + 1] - nums[j] == d; j++)
                right++;

            result = max(result, left + 1 + right);
        }

        return result;
    }
};
```

---

## Key Takeaways

- The solution effectively combines greedy extension of existing sequences with a specific check for merging separated sequences, covering the primary strategies for maximizing the arithmetic subarray length.
- The use of the 'gap' variable to determine the necessary adjustment for merging segments is a key algorithmic trick that simplifies the calculation of the optimal sequence length.
