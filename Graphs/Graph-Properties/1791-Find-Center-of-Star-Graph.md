# 1791. Find Center of Star Graph

- **Difficulty:** Easy
- **Topic:** Graph, Array
- **Time Complexity:** O(1)
- **Space Complexity:** O(1)

## Problem Statement

Given an undirected star graph, return the center node.

A star graph contains one center node connected to every other node.

### Example

**Input:**
```cpp
edges = [[1,2], [2,3], [4,2]]
```

**Output:**
```cpp
2
```

## Intuition

Since every edge in a star graph contains the center node, we only
need to examine the first two edges.

Consider:

```text
    1
    |
3---2---4
```

First edge: `[1, 2]`

Second edge: `[2, 3]`

The common node is `2`, which is the center.

## Approach

1. Store the first edge in `firstEdge`.
2. Store the second edge in `secondEdge`.
3. Compare `firstEdge[0]` with both nodes of `secondEdge`.
4. If a match exists, return `firstEdge[0]`.
5. Otherwise, return `firstEdge[1]`.

## C++ Solution

```cpp
class Solution {
public:
    int findCenter(vector<vector<int>>& edges) {
        vector<int> firstEdge = edges[0];
        vector<int> secondEdge = edges[1];

        return (firstEdge[0] == secondEdge[0] ||
                firstEdge[0] == secondEdge[1])
                ? firstEdge[0] : firstEdge[1];
    }
};
```

## Understanding the Condition

```cpp
firstEdge[0] == secondEdge[0] ||
firstEdge[0] == secondEdge[1]
```

We are checking whether the first node of the first edge
also exists in the second edge.

- If true, `firstEdge[0]` is the center.
- If false, `firstEdge[1]` must be the center.

This works because the input is guaranteed to be a valid
star graph.

## Dry Run

### Case 1: First node is the center

```text
firstEdge  = [1, 2]
secondEdge = [1, 3]

1 == 1 || 1 == 3
 true  || false

Return firstEdge[0] = 1
```

### Case 2: Second node is the center

```text
firstEdge  = [1, 2]
secondEdge = [2, 3]

1 == 2 || 1 == 3
 false || false

Return firstEdge[1] = 2
```

### Case 3: Center appears at the end

```text
firstEdge  = [2, 1]
secondEdge = [3, 2]

2 == 3 || 2 == 2
 false || true

Return firstEdge[0] = 2
```

## Complexity Analysis

### Time Complexity: O(1)

We perform at most two comparisons, regardless of the
number of nodes or edges.

### Space Complexity: O(1)

We store only two edges, each containing exactly two integers.

## Key Takeaways

- Exploit the structural properties of a graph.
- Avoid unnecessary graph traversal.
- Use logical OR (`||`) to check multiple conditions.
- Use the ternary operator for conditional returns.
- Always look for mathematical observations before
  implementing BFS or DFS.
