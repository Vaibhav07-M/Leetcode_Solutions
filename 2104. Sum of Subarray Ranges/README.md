# 2104. Sum of Subarray Ranges

**Difficulty:** `Medium`  
**Tags:** `Array`, `Stack`, `Monotonic Stack`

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

[LeetCode — 2104. Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/)

---

## Problem Summary

You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray.  
Return the sum of all subarray ranges of nums.

---

## Examples

### Example 1
**Input:** `nums = [1,2,3]`  
**Output:** `4`  
**Explanation:**
- The 6 subarrays of nums are the following:
- [1], range = largest - smallest = 1 - 1 = 0
- [2], range = 2 - 2 = 0
- [3], range = 3 - 3 = 0
- [1,2], range = 2 - 1 = 1
- [2,3], range = 3 - 2 = 1
- [1,2,3], range = 3 - 1 = 2
- So the sum of all ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.

### Example 2
**Input:** `nums = [1,3,3]`  
**Output:** `4`  
**Explanation:**
- The 6 subarrays of nums are the following:
- [1], range = largest - smallest = 1 - 1 = 0
- [3], range = 3 - 3 = 0
- [3], range = 3 - 3 = 0
- [1,3], range = 3 - 1 = 2
- [3,3], range = 3 - 3 = 0
- [1,3,3], range = 3 - 1 = 2
- So the sum of all ranges is 0 + 0 + 0 + 2 + 0 + 2 = 4.

### Example 3
**Input:** `nums = [4,-2,-3,4,1]`  
**Output:** `59`  
**Explanation:**
- The sum of all subarray ranges of nums is 59.

---

## Intuition

The problem revolves around array, stack, monotonic stack. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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

    //Next smaller to left (index), -1 if none
    vector<int> getNSL(vector<int>& arr, int n) {
        vector<int> result(n);
        stack<int> st;

        for(int i = 0; i<n; i++) {
            if(st.empty()) {
                result[i] = -1;
            } else {
                while(!st.empty() && arr[st.top()] > arr[i]) //strictly greater gets popped
                    st.pop();

                result[i] = st.empty() ? -1 : st.top();
            }
            st.push(i);
        }

        return result;
    }

    //Next smaller to right (index), n if none
    vector<int> getNSR(vector<int>& arr, int n) {
        vector<int> result(n);
        stack<int> st;

        for(int i = n-1; i>=0; i--) {
            if(st.empty()) {
                result[i] = n;
            } else {
                while(!st.empty() && arr[st.top()] >= arr[i]) //non-strictly greater gets popped
                    st.pop();

                result[i] = st.empty() ? n : st.top();
            }
            st.push(i);
        }

        return result;
    }

    //Next greater to left (index), -1 if none
    vector<int> getNGL(vector<int>& arr, int n) {
        vector<int> result(n);
        stack<int> st;

        for(int i = 0; i<n; i++) {
            if(st.empty()) {
                result[i] = -1;
            } else {
                while(!st.empty() && arr[st.top()] < arr[i]) //strictly smaller gets popped
                    st.pop();

                result[i] = st.empty() ? -1 : st.top();
            }
            st.push(i);
        }

        return result;
    }

    //Next greater to right (index), n if none
    vector<int> getNGR(vector<int>& arr, int n) {
        vector<int> result(n);
        stack<int> st;

        for(int i = n-1; i>=0; i--) {
            if(st.empty()) {
                result[i] = n;
            } else {
                while(!st.empty() && arr[st.top()] <= arr[i]) //non-strictly smaller gets popped
                    st.pop();

                result[i] = st.empty() ? n : st.top();
            }
            st.push(i);
        }

        return result;
    }

    //Sum of all subarray minimums (Similar : Leetcode-907 - https://www.youtube.com/watch?v=HRQB7-D2bi0)
    long long sumSubarrayMins(vector<int>& arr, int n) {
        vector<int> NSL = getNSL(arr, n);
        vector<int> NSR = getNSR(arr, n);

        long long sum = 0;

        for(int i = 0; i<n; i++) {
            long long left  = i - NSL[i];  //choices for left end
            long long right = NSR[i] - i;  //choices for right end

            sum += 1LL * arr[i] * left * right;
        }

        return sum;
    }

    //Sum of all subarray maximums
    long long sumSubarrayMaxs(vector<int>& arr, int n) {
        vector<int> NGL = getNGL(arr, n);
        vector<int> NGR = getNGR(arr, n);

        long long sum = 0;

        for(int i = 0; i<n; i++) {
            long long left  = i - NGL[i];  //choices for left end
            long long right = NGR[i] - i;  //choices for right end

            sum += 1LL * arr[i] * left * right;
        }

        return sum;
    }

    long long subArrayRanges(vector<int>& nums) {
        int n = nums.size();

        //sum(max - min) = sum(max) - sum(min)
        return sumSubarrayMaxs(nums, n) - sumSubarrayMins(nums, n);
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Stack, Monotonic Stack patterns often reduce an apparently complex problem to a few simple rules.
