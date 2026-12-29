# 3530. Maximum Profit from Valid Topological Order in DAG

**Difficulty:** `Hard`  
**Tags:** `Array`, `Dynamic Programming`, `Bit Manipulation`, `Graph Theory`, `Topological Sort`, `Bitmask`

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

[LeetCode — 3530. Maximum Profit from Valid Topological Order in DAG](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)

---

## Problem Summary

You are given a Directed Acyclic Graph (DAG) with n nodes labeled from 0 to n - 1, represented by a 2D array edges, where edges[i] = [ui, vi] indicates a directed edge from node ui to vi. Each node has an associated score given in an array score, where score[i] represents the score of node i.  
You must process the nodes in a valid topological order. Each node is assigned a 1-based position in the processing order.

---

## Examples

_No examples provided._

---

## Intuition

The problem revolves around array, dynamic programming, bit manipulation, graph theory, topological sort, bitmask. The key observation is that only the structure imposed by the constraints matters — once that pattern is identified, the solution follows directly from it.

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
    int memo[1 << 22];

    int solve(int mask, int n, vector<int>& indegree, unordered_map<int, vector<int>>& adj, vector<int>& score) {
        if (mask == (1 << n) - 1) 
            return 0;

        if (memo[mask] != -1) 
            return memo[mask];

        int pos = __builtin_popcount(mask) + 1;
        int best = 0;

        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) //ith node is already visited
                continue;

            if (indegree[i] != 0) //Parents are pending to be visited
                continue;

            for (int child : adj[i]) 
                indegree[child]--;

            best = max(best, score[i] * pos + solve(mask | (1 << i), n, indegree, adj, score));

            for (int child : adj[i]) 
                indegree[child]++;
        }

        return memo[mask] = best;
    }

    int maxProfit(int n, vector<vector<int>>& edges, vector<int>& score) {
        unordered_map<int, vector<int>> adj;
        vector<int> indegree(n, 0);

        for (auto& edge : edges) {
            int u = edge[0];
            int v = edge[1];

            adj[u].push_back(v);
            indegree[v]++;
        }

        memset(memo, -1, sizeof(memo));

        return solve(0, n, indegree, adj, score);
    }
};
```

---

## Key Takeaways

- Identify the invariant the problem is really asking about before coding.
- Array, Dynamic Programming, Bit Manipulation, Graph Theory, Topological Sort, Bitmask patterns often reduce an apparently complex problem to a few simple rules.
