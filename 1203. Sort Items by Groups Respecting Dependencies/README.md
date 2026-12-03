# 1203. Sort Items by Groups Respecting Dependencies

**Difficulty:** `Hard`  
**Tags:** `Depth-First Search`, `Breadth-First Search`, `Graph Theory`, `Topological Sort`, `Directed Acyclic Graph`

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

[LeetCode — 1203. Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/)

---

## Problem Summary

The problem requires sorting 'n' items into a linear order while respecting two constraints: (1) items belonging to the same group must be adjacent, and (2) the order must satisfy a set of 'before' dependencies (e.g., item A must come before item B). The solution employs a two-step topological sorting approach to first order the groups and then the items within those groups.

---

## Examples

### Example 1
**Input:** `n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3,6],[],[],[]]`  
**Output:** `[6,3,4,1,5,2,0,7]`  

### Example 2
**Input:** `n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1], beforeItems = [[],[6],[5],[6],[3],[],[4],[]]`  
**Output:** `[]`  
**Explanation:**
- This is the same as example 1 except that 4 needs to be before 6 in the sorted list.

---

## Intuition

The core insight is to decouple the problem into two distinct graphs: one for the groups and one for the items. By performing a topological sort on the group graph, we establish a global order for the groups. Then, by sorting the items within each group based on their specific dependencies, we ensure that both the inter-group and intra-group constraints are satisfied simultaneously.

---

## Approach

1. Assign a unique group number to each item, including those without a specified group (assigned to a new group index 'm').
2. Construct two directed graphs: 'itemGraph' for item-to-item dependencies and 'groupGraph' for group-to-group dependencies, along with their corresponding indegree arrays.
3. Populate the graphs by iterating through the 'beforeItems' list, adding edges and incrementing indegrees for both items and groups.
4. Perform a topological sort on the 'groupGraph' to determine the order of the groups.
5. Perform a topological sort on the 'itemGraph' to determine the order of items within each group.
6. Combine the results by iterating through the sorted groups and appending the sorted items of each group to the final output list.

---

## Complexity

| Metric | Complexity |
|--------|------------|
| **Time** | `O(n + m + e)` — The time complexity is dominated by the construction of the adjacency lists and the two topological sort operations. Building the graphs takes O(n + m + e), where 'e' is the number of edges in both graphs. The topological sort for both graphs is linear relative to the number of nodes and edges, resulting in a total complexity of O(n + m + e). |
| **Space** | `O(n + m + e)` — The space complexity is determined by the storage required for the adjacency lists (itemGraph and groupGraph) and the indegree arrays. Since the graphs are sparse (represented as lists), the space used is proportional to the number of nodes (n + m) and the number of edges (e). |

---

## Code (C++)

```cpp
class Solution {
public:
    vector<int> topoSort(unordered_map<int, vector<int>>& adj, vector<int>& indegree)  {
	    queue<int> que;

	    //1. Fill que, indegree with 0
	    for(int i = 0; i < adj.size(); i++) {
	        if(indegree[i] == 0) {
	            que.push(i);
	        }
	    }
	    
	    //2. Simple BFS
	    vector<int> result;
	    while(!que.empty()) {
	        int u = que.front();
	        result.push_back(u);
	        que.pop();
	        
	        for(int &v : adj[u]) {
	            indegree[v]--;
	            
	            if(indegree[v] == 0) {
	                que.push(v);
	            }
	            
	        }
	    }
	    
	    return result.size() == adj.size() ? result : vector<int>();
	}
    
    vector<int> sortItems(int n, int m, vector<int>& group, vector<vector<int>>& beforeItems) {

        //Step-1 (assign group numbers to all)
        for (int i = 0; i < n; i++) {
            if (group[i] == -1) {
                group[i] = m++;
            }
        }
        
        //Step-2 (Make itemGraph and itemIndegree) - For Topological Sorting
        unordered_map<int, vector<int>> itemGraph;
        vector<int> itemIndegree(n, 0);
        for (int i = 0; i < n; ++i) {
            itemGraph[i] = vector<int>();
        }
        
        //Step-3 (Make groupGraph and groupIndegree) - For Topological Sorting
        unordered_map<int, vector<int>> groupGraph;
        vector<int> groupIndegree(m, 0);
        for (int i = 0; i < m; ++i) {
            groupGraph[i] = vector<int>();
        }
        
        //Step-4 (Fill itemGraph, itemIndegree, groupGraph, groupIndegree)
        
        for (int i = 0; i < n; i++) {
            
            for (int prev : beforeItems[i]) {
                
                itemGraph[prev].push_back(i);
                itemIndegree[i]++;
                
                if (group[i] != group[prev]) {
                    int prevItemGroup = group[prev];
                    int currItemGroup = group[i];
                    
                    groupGraph[prevItemGroup].push_back(currItemGroup);
                    groupIndegree[currItemGroup]++;
                }
            }
        }
        
        //Step-5 (Call TopoSort for both Graphs)
        vector<int> itemOrder  = topoSort(itemGraph, itemIndegree);
        vector<int> groupOrder = topoSort(groupGraph, groupIndegree);
        
        if (itemOrder.empty() || groupOrder.empty()) {
            return vector<int>();
        }
        
        unordered_map<int, vector<int>> groupToItemsInOrder;
        for (int item : itemOrder) {
            int itemGroup = group[item];
            groupToItemsInOrder[itemGroup].push_back(item);
        }
        
        vector<int> result;
        for (int group : groupOrder) {
            result.insert(result.end(), groupToItemsInOrder[group].begin(), groupToItemsInOrder[group].end());
        }
        
        return result;
    }
};
```

---

## Key Takeaways

- This problem demonstrates the power of decomposing a complex constraint problem into simpler sub-problems (groups vs. items) that can be solved independently and then combined.
- Topological sorting is a robust technique for finding a linear ordering in a directed acyclic graph (DAG), which is essential for dependency resolution in this context.
- The solution effectively handles the case where items do not belong to any group by treating them as members of a new, unique group.
