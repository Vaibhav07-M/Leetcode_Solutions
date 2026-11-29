# 2076. Process Restricted Friend Requests

**Difficulty:** `Hard`  
**Tags:** `Union-Find`, `Graph Theory`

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

[LeetCode — 2076. Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/)

---

## Problem Summary

The problem involves managing a social network where people can send friend requests. However, there are 'restrictions' that prevent certain pairs of people from becoming friends, either directly or indirectly. The goal is to process a list of friend requests in order and determine which ones are successful (i.e., do not violate any restrictions).

---

## Examples

### Example 1
**Input:** `n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]`  
**Output:** `[true,false]`  
**Explanation:**
- Request 0: Person 0 and person 2 can be friends, so they become direct friends.
- Request 1: Person 2 and person 1 cannot be friends since person 0 and person 1 would be indirect friends (1--2--0).

### Example 2
**Input:** `n = 3, restrictions = [[0,1]], requests = [[1,2],[0,2]]`  
**Output:** `[true,false]`  
**Explanation:**
- Request 0: Person 1 and person 2 can be friends, so they become direct friends.
- Request 1: Person 0 and person 2 cannot be friends since person 0 and person 1 would be indirect friends (0--2--1).

### Example 3
**Input:** `n = 5, restrictions = [[0,1],[1,2],[2,3]], requests = [[0,4],[1,2],[3,1],[3,4]]`  
**Output:** `[true,false,true,false]`  
**Explanation:**
- Request 0: Person 0 and person 4 can be friends, so they become direct friends.
- Request 1: Person 1 and person 2 cannot be friends since they are directly restricted.
- Request 2: Person 3 and person 1 can be friends, so they become direct friends.
- Request 3: Person 3 and person 4 cannot be friends since person 0 and person 1 would be indirect friends (0--4--3--1).

---

## Intuition

The core insight is to use a Union-Find (Disjoint Set) data structure to represent the network. Each connected component in the Union-Find corresponds to a group of people who are all friends with each other. When processing a friend request, we check if the two people are already in the same group (which would mean they are already friends). If they are in different groups, we must check if merging them would violate any restrictions. Specifically, we look for any restriction where one person is in the first group and the other is in the second group; if such a restriction exists, the request is denied. If no restriction is violated, we merge the two groups using the Union operation.

---

## Approach

1. Initialize a Union-Find structure with 'n' elements, each representing a person. Initially, each person is in their own group.
2. Iterate through the list of friend requests. For each request (u, v):
3. Find the root of the group containing 'u' (rootU) and the root of the group containing 'v' (rootV).
4. If rootU equals rootV, the people are already friends, so the request is successful.
5. If rootU does not equal rootV, check for conflicts: iterate through the 'restrictions' list. If you find a restriction where one person is in the 'u' group and the other is in the 'v' group, the request is denied.
6. If no conflict is found, merge the 'u' and 'v' groups using the Union operation, and mark the request as successful.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(R * (R + N))` — The time complexity is dominated by the nested loops. For each of the 'R' requests, we may need to check against all 'R' existing restrictions (in the worst case, though usually fewer) and potentially merge groups. The find and union operations are typically O(log* N), but the overall complexity is linear in the number of requests and restrictions. |
| **Space** | `O(N)` — The space complexity is determined by the Union-Find data structure, which requires an array of size 'N' to store the parent pointers and ranks. The result vector also takes O(R) space, but the primary storage is for the network representation. |

---

## Code (C++)

```cpp
class Solution {
public:
    vector<int> parent;
    vector<int> rank;

    int find(int x) {
        if (x == parent[x])
            return x;

        return parent[x] = find(parent[x]);
    }

    void Union(int x, int y) {
        int x_parent = find(x);
        int y_parent = find(y);

        if (x_parent == y_parent)
            return;

        if (rank[x_parent] > rank[y_parent]) {
            parent[y_parent] = x_parent;
        } else if (rank[x_parent] < rank[y_parent]) {
            parent[x_parent] = y_parent;
        } else {
            parent[x_parent] = y_parent;
            rank[y_parent]++;
        }
    }

    vector<bool> friendRequests(int n, vector<vector<int>>& restrictions, vector<vector<int>>& requests) {
        parent.resize(n);
        rank.assign(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        vector<bool> result;

        for (auto& request : requests) {
            int u = request[0];
            int v = request[1];

            int rootU = find(u);
            int rootV = find(v);

            bool canBeFriends = true;

            // If they're in different group
            if (rootU != rootV) {
                for (auto& restriction : restrictions) {
                    int rootX = find(restriction[0]);
                    int rootY = find(restriction[1]);

                    // One restricted person is in U's group, the other in V's group
                    if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                        canBeFriends = false;
                        break;
                    }
                }
            }

            if (canBeFriends)
                Union(u, v);

            result.push_back(canBeFriends);
        }

        return result;
    }
};
```

---

## Key Takeaways

- Union-Find is a powerful tool for managing connectivity and grouping in networks.
- When processing dynamic constraints (like friend requests), it is often necessary to check for conflicts with existing data before making changes.
- The 'find' operation is crucial for determining if two elements are already connected or if a merge would cause a conflict.
