# 3500. Minimum Cost to Divide Array Into Subarrays

**Difficulty:** `Hard`  
**Tags:** `Array`, `Dynamic Programming`, `Prefix Sum`, `Li Chao Tree`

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

[LeetCode — 3500. Minimum Cost to Divide Array Into Subarrays](https://leetcode.com/problems/minimum-cost-to-divide-array-into-subarrays/)

---

## Problem Summary

You are given two integer arrays, nums and cost, of the same size, and an integer k.  
You can divide nums into subarrays. The cost of the ith subarray consisting of elements nums[l..r] is:

---

## Examples

_No examples provided._

---

## Intuition

The problem revolves around array, dynamic programming, prefix sum, li chao tree. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
    typedef long long ll;
    int n;
    ll memo[1001];

    ll solve(int l, int k, vector<ll>& prefixNums, vector<ll>& prefixCost) {

        if(l == n) {
            return 0;
        }

        if(memo[l] != -1) {
            return memo[l];
        }

        ll best = LLONG_MAX;

        ll costBeforeStart  = (l > 0) ? prefixCost[l-1] : 0;
        ll remainingCostSum = prefixCost[n-1] - costBeforeStart; //[l...n-1] ka cost sum milgaya

        for(int r = l; r < n; r++) {
            ll subarrayCostSum = prefixCost[r] - costBeforeStart; //l...r ka cost sum
            
            //current subarray l...r = X+Y
            ll currSubArrayCost = (prefixNums[r] * subarrayCostSum) + (k * remainingCostSum);

            best = min(best, currSubArrayCost + solve(r+1, k, prefixNums, prefixCost));
        }

        return memo[l] = best;
    }

    ll minimumCost(vector<int>& nums, vector<int>& cost, int k) {
        n = nums.size();

        vector<ll> prefixNums(n);
        vector<ll> prefixCost(n);

        prefixNums[0] = nums[0];
        prefixCost[0] = cost[0];

        for(int i = 1; i < n; i++) {
            prefixNums[i] = prefixNums[i-1] + nums[i];
            prefixCost[i] = prefixCost[i-1] + cost[i];
        }

        memset(memo, -1, sizeof(memo));


        return solve(0, k, prefixNums, prefixCost);
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Dynamic Programming, Prefix Sum, Li Chao Tree patterns often reduce an apparently complex problem to a few simple rules.
