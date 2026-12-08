# 2256. Minimum Average Difference

**Difficulty:** `Medium`  
**Tags:** `Array`, `Prefix Sum`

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

[LeetCode — 2256. Minimum Average Difference](https://leetcode.com/problems/minimum-average-difference/)

---

## Problem Summary

The problem requires finding the index with the minimum average difference in a given integer array. The average difference is calculated as the absolute difference between the average of the first i+1 elements and the average of the last n-i-1 elements, with both averages rounded down to the nearest integer. If multiple indices have the same minimum difference, the smallest index is returned.

---

## Examples

### Example 1
**Input:** `nums = [2,5,3,9,5,3]`  
**Output:** `3`  
**Explanation:**
- The average difference of index 0 is: |2 / 1 - (5 + 3 + 9 + 5 + 3) / 5| = |2 / 1 - 25 / 5| = |2 - 5| = 3.
- The average difference of index 1 is: |(2 + 5) / 2 - (3 + 9 + 5 + 3) / 4| = |7 / 2 - 20 / 4| = |3 - 5| = 2.
- The average difference of index 2 is: |(2 + 5 + 3) / 3 - (9 + 5 + 3) / 3| = |10 / 3 - 17 / 3| = |3 - 5| = 2.
- The average difference of index 3 is: |(2 + 5 + 3 + 9) / 4 - (5 + 3) / 2| = |19 / 4 - 8 / 2| = |4 - 4| = 0.
- The average difference of index 4 is: |(2 + 5 + 3 + 9 + 5) / 5 - 3 / 1| = |24 / 5 - 3 / 1| = |4 - 3| = 1.
- The average difference of index 5 is: |(2 + 5 + 3 + 9 + 5 + 3) / 6 - 0| = |27 / 6 - 0| = |4 - 0| = 4.
- The average difference of index 3 is the minimum average difference so return 3.

### Example 2
**Input:** `nums = [0]`  
**Output:** `0`  
**Explanation:**
- The only index is 0 so return 0.
- The average difference of index 0 is: |0 / 1 - 0| = |0 - 0| = 0.

---

## Intuition

The solution uses a prefix sum approach to efficiently calculate the left and right averages. By iterating through the array, we can accumulate the sum of the elements seen so far (left sum) and subtract it from the total sum to get the right sum. This allows for constant-time calculation of the averages at each step, enabling a linear search to find the index with the minimum difference.

---

## Approach

1. Calculate the total sum of the array by iterating through all elements.
2. Initialize variables for the left sum (LS), right sum (RS), minimum result, and index.
3. Iterate through the array from index 0 to n-1:
4. Add the current element to the left sum.
5. Calculate the right sum as the total sum minus the left sum.
6. Compute the left average (LS / (i+1)) and right average (RS / (n-i-1), with a special case for the last index where the right average is 0).
7. Calculate the absolute difference between the two averages.
8. If the difference is smaller than the current minimum, update the minimum result and the index.
9. Return the index with the minimum average difference.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The solution involves a single pass through the array to calculate the total sum, followed by a second pass to compute the averages and differences. Since both loops run in linear time relative to the array size n, the overall time complexity is O(n). |
| **Space** | `O(1)` — The space complexity is constant because the algorithm uses only a fixed number of variables (sum, LS, RS, result, idx) to store intermediate values. No additional data structures or arrays proportional to the input size are required. |

---

## Code (C++)

```cpp
class Solution {
public:
    int minimumAverageDifference(vector<int>& nums) {
        int n = nums.size();
        
        //Total Sum
        long long sum = 0;
        for(int i = 0; i<n; i++) {
            sum += nums[i];
        }
        
        long long LS = 0;
        long long RS = 0;
        
        int result = INT_MAX;
        int idx    = -1;
        
        for(int i = 0; i<n; i++) {
            LS += nums[i]; //nikalte chalenge
            RS  = sum-LS; //LS+RS = sum
            
            int n1 = i+1;
            int n2  = n-n1; //n1+n2 = n
            
            long long left_avg  = LS/n1;
            long long right_avg = (i==n-1) ? 0 : RS/n2;
            
            int diff = abs(left_avg - right_avg);
            
            if(result > diff) {
                result = diff;
                idx = i;
            }
        }
        
        return idx;
    }
};
```

---

## Key Takeaways

- The problem demonstrates the application of prefix sums to efficiently compute averages over different segments of an array.
- It highlights the importance of handling edge cases, such as the last index where the right average is zero.
- The solution provides a clear example of how to iterate through data to find an optimal index based on a specific metric (minimum average difference).
