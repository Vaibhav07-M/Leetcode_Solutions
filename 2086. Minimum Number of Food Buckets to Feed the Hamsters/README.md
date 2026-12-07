# 2086. Minimum Number of Food Buckets to Feed the Hamsters

**Difficulty:** `Medium`  
**Tags:** `String`, `Dynamic Programming`, `Greedy`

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

[LeetCode — 2086. Minimum Number of Food Buckets to Feed the Hamsters](https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/)

---

## Problem Summary

The problem requires determining the minimum number of food buckets needed to feed all hamsters in a given string. A hamster can be fed if there is a food bucket immediately to its left or right. The goal is to place buckets at empty indices to ensure every hamster is fed, or report if it is impossible.

---

## Examples

### Example 1
**Input:** `hamsters = "H..H"`  
**Output:** `2`  
**Explanation:**
- We place two food buckets at indices 1 and 2.
- It can be shown that if we place only one food bucket, one of the hamsters will not be fed.

### Example 2
**Input:** `hamsters = ".H.H."`  
**Output:** `1`  
**Explanation:**
- We place one food bucket at index 2.

### Example 3
**Input:** `hamsters = ".HHH."`  
**Output:** `-1`  
**Explanation:**
- If we place a food bucket at every empty index as shown, the hamster at index 2 will not be able to eat.

---

## Intuition

The solution uses a greedy approach, iterating through the string from left to right. For each hamster encountered, it checks the adjacent indices to see if a bucket is already present or if an empty space is available to place a new bucket. The algorithm prioritizes placing buckets to the right of the current hamster to maximize coverage and minimize the total number of buckets needed.

---

## Approach

1. Initialize a counter for the number of food buckets and a pointer to the current index.
2. Iterate through the string. If the current character is a hamster ('H'), check the adjacent indices.
3. If the index to the right is empty ('.'), place a bucket there and move the pointer three steps forward (to skip the bucket and the next empty space).
4. If the index to the left is empty, place a bucket there and move the pointer one step forward.
5. If neither adjacent index is empty, it is impossible to feed this hamster, so return -1.
6. If the current character is an empty space, simply move the pointer forward.
7. Return the total count of placed buckets.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n)` — The algorithm iterates through the string once, performing constant-time checks for each character. The while loop runs until the end of the string, resulting in linear time complexity relative to the length of the input. |
| **Space** | `O(1)` — The solution uses only a few integer variables (count and i) and does not require any additional data structures or arrays that scale with the input size, making the space complexity constant. |

---

## Code (C++)

```cpp
class Solution {
public:
    int minimumBuckets(string hamsters) {
        int n = hamsters.size();

        int count = 0;
        int i = 0;

        while(i < n) {
            if(hamsters[i] == 'H') {
                if(i+1 < n && hamsters[i+1] == '.') {
                    count++;
                    i += 3;
                } else if(i-1 >= 0 && hamsters[i-1] == '.') {
                    count++;
                    i += 1;
                } else {
                    return -1;
                }
            } else {
                i++;
            }
        }

        return count;
    }
};
```

---

## Key Takeaways

- A greedy strategy can be effective for this type of placement problem, minimizing the number of resources needed.
- Checking adjacent indices allows for efficient decision-making on where to place food buckets.
- The algorithm correctly identifies scenarios where it is impossible to feed all hamsters, returning -1 as specified.
