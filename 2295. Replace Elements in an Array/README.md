# 2295. Replace Elements in an Array

**Difficulty:** `Medium`  
**Tags:** `Array`, `Hash Table`, `Simulation`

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

[LeetCode — 2295. Replace Elements in an Array](https://leetcode.com/problems/replace-elements-in-an-array/)

---

## Problem Summary

The problem involves updating an array of distinct integers by replacing specific elements with new values. Given a list of operations, each operation specifies a value to find in the array and a new value to replace it with. The goal is to return the modified array after all operations have been applied.

---

## Examples

### Example 1
**Input:** `nums = [1,2,4,6], operations = [[1,3],[4,7],[6,1]]`  
**Output:** `[3,2,7,1]`  
**Explanation:**
- We perform the following operations on nums:
- Replace the number 1 with 3. nums becomes [3,2,4,6].
- Replace the number 4 with 7. nums becomes [3,2,7,6].
- Replace the number 6 with 1. nums becomes [3,2,7,1].
- We return the final array [3,2,7,1].

### Example 2
**Input:** `nums = [1,2], operations = [[1,3],[2,1],[3,2]]`  
**Output:** `[2,1]`  
**Explanation:**
- We perform the following operations to nums:
- Replace the number 1 with 3. nums becomes [3,2].
- Replace the number 2 with 1. nums becomes [3,1].
- Replace the number 3 with 2. nums becomes [2,1].
- We return the array [2,1].

---

## Intuition

To efficiently locate the index of the element to be replaced, a hash map is used to store the mapping from each array value to its index. This allows for constant-time lookup of the index during the update process. After updating the array, the hash map is also updated to reflect the new position of the replaced value.

---

## Approach

1. Create a hash map to store the index of each element in the input array.
2. Iterate through the list of operations.
3. For each operation, use the hash map to find the index of the element to be replaced.
4. Update the array at that index with the new value specified in the operation.
5. Update the hash map to reflect the new position of the replaced value.
6. Return the modified array.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n + m)` — The initial population of the hash map takes O(n) time. Each of the m operations involves a constant-time lookup and update, resulting in a total time complexity of O(n + m). |
| **Space** | `O(n)` — The space complexity is dominated by the hash map used to store the index of each element, which requires O(n) space. The output array is a modification of the input, so it does not contribute to additional space complexity beyond the input size. |

---

## Code (C++)

```cpp
class Solution {
public:
    vector<int> arrayChange(vector<int>& nums, vector<vector<int>>& operations) {
        unordered_map<int, int> d;
        for (int i = 0; i < nums.size(); ++i) {
            d[nums[i]] = i;
        }
        for (auto& op : operations) {
            int x = op[0], y = op[1];
            nums[d[x]] = y;
            d[y] = d[x];
        }
        return nums;
    }
};
```

---

## Key Takeaways

- Using a hash map for index lookup significantly improves the efficiency of finding elements in an array compared to linear search.
- The solution demonstrates a clear separation between the data structure for storage (array) and the data structure for efficient retrieval (hash map).
- The approach is robust against duplicate values in the operations list, as the hash map is updated to track the new location of the replaced element.
