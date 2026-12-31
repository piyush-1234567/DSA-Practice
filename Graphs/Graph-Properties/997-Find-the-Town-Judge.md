# 997. Find the Town Judge

## Problem Information

- **Difficulty:** Easy
- **Language:** C++
- **Primary Topic:** Graph
- **Secondary Topics:** Directed Graph, In-Degree, Out-Degree
- **Pattern:** Degree Counting
- **Problem Link:** [LeetCode 997](https://leetcode.com/problems/find-the-town-judge/)

---

## 1. Problem Statement

There are `n` people in a town, labeled from `1` to `n`.

We are given a 2D array `trust`, where:

```cpp
trust[i] = {a, b};
```

means person `a` trusts person `b`.

The town judge must satisfy two conditions:

1. The judge trusts nobody.
2. Everyone else trusts the judge.

Return the judge's label if one exists. Otherwise, return `-1`.

---

## 2. Understanding the Problem

### Example

**Input:**

```cpp
n = 3;
trust = {{1, 3}, {2, 3}};
```

### Graph Representation

```mermaid
graph LR
    A((1)) --> C((3))
    B((2)) --> C
```

- Person 1 trusts person 3.
- Person 2 trusts person 3.
- Person 3 trusts nobody.
- Everyone else trusts person 3.

**Output:**

```text
3
```

---

## 3. Identifying the Graph Pattern

We can represent the problem as a directed graph.

- Each person represents a node.
- Each trust relationship represents a directed edge.

For an edge `a → b`:

- Person `a` trusts person `b`.
- Person `b` is trusted by person `a`.

### In-Degree

The number of incoming edges to a node.

### Out-Degree

The number of outgoing edges from a node.

For the town judge:

```text
In-Degree  = n - 1
Out-Degree = 0
```

| Property | Required Value |
|----------|----------------|
| In-Degree | n - 1 |
| Out-Degree | 0 |
| Trusts anyone | No |
| Trusted by everyone else | Yes |

---

## 4. Brute Force Approach

For every person:

1. Check whether they trust anyone.
2. Check whether everyone else trusts them.
3. Return the person if both conditions are satisfied.

### Time Complexity

For every person, we may need to traverse all trust relationships.

```text
O(n * E)
```

Where:

- `n` = Number of people.
- `E` = Number of trust relationships.

We can optimize this by processing each relationship only once.

---

## 5. Optimized Approach — Single Score Array

### Key Insight

Instead of maintaining separate in-degree and out-degree arrays, we can maintain a single score array.

```cpp
vector<int> Score(n + 1, 0);
```

Define the score of each person as:

```text
Score[i] = In-Degree[i] - Out-Degree[i]
```

For every trust relationship:

```text
a → b
```

We perform:

```cpp
Score[a]--;
Score[b]++;
```

### Why?

- If a person trusts someone, their score decreases by 1.
- If a person is trusted by someone, their score increases by 1.

The town judge must have:

```text
Score[judge] = In-Degree - Out-Degree

             = (n - 1) - 0

             = n - 1
```

Therefore, we simply find a person whose score equals `n - 1`.

---

## 6. Why Does the Score Approach Work?

For any person:

```text
In-Degree <= n - 1
Out-Degree >= 0
```

Therefore:

```text
Score = In-Degree - Out-Degree

Maximum Score = n - 1
```

To achieve the maximum score of `n - 1`, both conditions must be satisfied:

- In-Degree must be `n - 1`.
- Out-Degree must be `0`.

### Example: n = 4

| In-Degree | Out-Degree | Score | Judge? |
|-----------|------------|-------|--------|
| 3 | 0 | 3 | Yes |
| 3 | 1 | 2 | No |
| 2 | 0 | 2 | No |
| 1 | 0 | 1 | No |
| 0 | 2 | -2 | No |

Only a person with a score of `3` can be the judge.

This works because the problem guarantees unique trust relationships and no self-trust.

---

## 7. Algorithm

1. Create a score array of size `n + 1`, initialized with zero.
2. Traverse every trust relationship `{a, b}`.
3. Decrement `Score[a]`.
4. Increment `Score[b]`.
5. Traverse all people from `1` to `n`.
6. If `Score[i] == n - 1`, return `i`.
7. Otherwise, return `-1`.

---

## 8. Complete C++ Solution

```cpp
class Solution {
public:
    int findJudge(int n, vector<vector<int>>& trust) {

        vector<int> Score(n + 1, 0);

        // Calculate incoming and outgoing trust.
        for (auto& tr : trust) {
            Score[tr[0]]--;
            Score[tr[1]]++;
        }

        // Find the town judge.
        for (int i = 1; i <= n; i++) {
            if (Score[i] == n - 1) {
                return i;
            }
        }

        return -1;
    }
};
```

---

## 9. Line-by-Line Explanation

### Step 1: Initialize the Score Array

```cpp
vector<int> Score(n + 1, 0);
```

We create an array of size `n + 1` because people are labeled from `1` to `n`.

For `n = 3`:

| Person | Score |
|--------|-------|
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |

Index `0` remains unused.

### Step 2: Process Trust Relationships

```cpp
for (auto& tr : trust) {
    Score[tr[0]]--;
    Score[tr[1]]++;
}
```

Suppose:

```cpp
tr = {1, 3};
```

This means:

```text
1 → 3
```

Person 1 trusts person 3.

```cpp
Score[1]--;
Score[3]++;
```

Result:

| Person | Score |
|--------|-------|
| 1 | -1 |
| 2 | 0 |
| 3 | 1 |

### Step 3: Find the Town Judge

```cpp
for (int i = 1; i <= n; i++) {
    if (Score[i] == n - 1) {
        return i;
    }
}
```

The judge must have a score of `n - 1`.

If such a person exists, return their label.

### Step 4: No Judge Found

```cpp
return -1;
```

If no person satisfies the condition, return `-1`.

---

## 10. Detailed Dry Run

### Input

```cpp
n = 4;

trust = {
    {1, 4},
    {2, 4},
    {3, 4}
};
```

### Graph Representation

```mermaid
graph TD
    A((1)) --> D((4))
    B((2)) --> D
    C((3)) --> D
```

### Initial State

```text
Person:   1   2   3   4
Score:    0   0   0   0
```

### Iteration 1

```cpp
tr = {1, 4};
```

```cpp
Score[1]--;
Score[4]++;
```

```text
Person:   1   2   3   4
Score:   -1   0   0   1
```

### Iteration 2

```cpp
tr = {2, 4};
```

```cpp
Score[2]--;
Score[4]++;
```

```text
Person:   1   2   3   4
Score:   -1  -1   0   2
```

### Iteration 3

```cpp
tr = {3, 4};
```

```cpp
Score[3]--;
Score[4]++;
```

```text
Person:   1   2   3   4
Score:   -1  -1  -1   3
```

### Complete Dry Run Table

| Trust Edge | Score[1] | Score[2] | Score[3] | Score[4] |
|------------|----------|----------|----------|----------|
| Initial | 0 | 0 | 0 | 0 |
| 1 → 4 | -1 | 0 | 0 | 1 |
| 2 → 4 | -1 | -1 | 0 | 2 |
| 3 → 4 | -1 | -1 | -1 | 3 |

### Finding the Judge

```text
Required Score = n - 1
               = 4 - 1
               = 3
```

| Person | Score | Judge? |
|--------|-------|--------|
| 1 | -1 | No |
| 2 | -1 | No |
| 3 | -1 | No |
| 4 | 3 | Yes |

### Final Output

```text
4
```

---

## 11. Edge Cases

### Case 1: Only One Person

```cpp
n = 1;
trust = {};
```

```text
Score[1] = 0
n - 1 = 0
```

Output:

```text
1
```

### Case 2: Nobody Trusts Anyone

```cpp
n = 3;
trust = {};
```

```text
Score = [0, 0, 0]
Required Score = 2
```

Output:

```text
-1
```

### Case 3: Potential Judge Trusts Someone

```cpp
n = 3;
trust = {{1, 3}, {2, 3}, {3, 1}};
```

```text
Person:   1   2   3
Score:    0  -1   1
```

Person 3 is trusted by everyone else but also trusts someone.

Therefore, person 3 cannot be the judge.

Output:

```text
-1
```

### Case 4: Everyone Trusts Everyone

```cpp
n = 3;
trust = {
    {1, 2}, {1, 3},
    {2, 1}, {2, 3},
    {3, 1}, {3, 2}
};
```

```text
Score = [0, 0, 0]
Required Score = 2
```

Output:

```text
-1
```

---

## 12. Alternative Approach — Two Degree Arrays

We can also maintain separate arrays for incoming and outgoing edges.

```cpp
class Solution {
public:
    int findJudge(int n, vector<vector<int>>& trust) {

        vector<int> inDegree(n + 1, 0);
        vector<int> outDegree(n + 1, 0);

        for (auto& tr : trust) {
            outDegree[tr[0]]++;
            inDegree[tr[1]]++;
        }

        for (int i = 1; i <= n; i++) {
            if (inDegree[i] == n - 1 &&
                outDegree[i] == 0) {
                return i;
            }
        }

        return -1;
    }
};
```

### Approach Comparison

| Feature | Two Arrays | Score Array |
|---------|------------|-------------|
| Time Complexity | O(n + E) | O(n + E) |
| Space Complexity | O(n) | O(n) |
| Number of Arrays | 2 | 1 |
| Memory Usage | Higher | Lower |

The score approach uses less auxiliary memory while maintaining the same asymptotic complexity.

---

## 13. Complexity Analysis

Let:

- `n` = Number of people.
- `E` = Number of trust relationships.

### Time Complexity

Processing trust relationships:

```text
O(E)
```

Searching for the judge:

```text
O(n)
```

Total:

```text
O(n + E)
```

### Space Complexity

We maintain a score array of size `n + 1`.

```text
O(n)
```

---

## 14. Common Mistakes

### Mistake 1: Reversing the Score Update

Incorrect:

```cpp
Score[tr[0]]++;
Score[tr[1]]--;
```

Correct:

```cpp
Score[tr[0]]--;
Score[tr[1]]++;
```

The person giving trust loses a point.

The person receiving trust gains a point.

### Mistake 2: Checking the Wrong Score

Incorrect:

```cpp
if (Score[i] == n)
```

Correct:

```cpp
if (Score[i] == n - 1)
```

The judge is trusted by everyone except themselves.

### Mistake 3: Using the Wrong Array Size

Incorrect:

```cpp
vector<int> Score(n, 0);
```

Correct:

```cpp
vector<int> Score(n + 1, 0);
```

People are labeled from `1` to `n`.

### Mistake 4: Forgetting the Single-Person Case

When `n = 1` and `trust` is empty, the answer is `1`.

The score approach handles this automatically.

---

## 15. Pattern Recognition

Whenever a problem involves:

- Directed relationships.
- Incoming and outgoing edges.
- Finding a special node.
- Counting relationships between entities.

Think about **In-Degree and Out-Degree**.

If only their difference matters, consider combining them into a single score array.

### General Formula

```text
Score[v] = In-Degree[v] - Out-Degree[v]
```

For every directed edge `u → v`:

```cpp
Score[u]--;
Score[v]++;
```

---

## 16. Revision Cheat Sheet

| Concept | Formula / Code |
|---------|----------------|
| Directed edge | u → v |
| Incoming edge | Score[v]++ |
| Outgoing edge | Score[u]-- |
| Score definition | In-Degree - Out-Degree |
| Judge condition | Score[i] == n - 1 |
| No judge | return -1 |
| Time complexity | O(n + E) |
| Space complexity | O(n) |

---

## 17. Revision Questions

Try answering these without looking at the solution.

1. Why is this problem a directed graph problem?
2. What is the difference between in-degree and out-degree?
3. Why do we decrement the source node's score?
4. Why do we increment the destination node's score?
5. Why must the judge's score equal `n - 1`?
6. Can a person who trusts someone have a score of `n - 1`?
7. Why do we allocate `n + 1` elements?
8. What happens when `n = 1`?
9. Can two town judges exist simultaneously?
10. Why is the score approach more memory-efficient than two arrays?

---

## 18. Similar LeetCode Problems

| Problem | Difficulty | Pattern |
|---------|------------|---------|
| [1791. Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/) | Easy | Graph |
| [1557. Minimum Number of Vertices to Reach All Nodes](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/) | Medium | In-Degree |
| [207. Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological Sort |
| [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Medium | Topological Sort |
| [841. Keys and Rooms](https://leetcode.com/problems/keys-and-rooms/) | Medium | Graph Traversal |
| [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) | Medium | Directed Graph |

---

## 19. Final Mental Model

```text
Trust Relationship: a → b
          |
          v
    Score[a]--
    Score[b]++
          |
          v
  Process all relationships
          |
          v
  Find Score[i] == n - 1
          |
     +----+----+
     |         |
    Yes        No
     |         |
 Return i   Return -1
```

### Most Important Insight

> The maximum possible score of any node is n - 1. A node can achieve this score only when everyone else trusts it and it trusts nobody.

---



## 20. Key Takeaways

- Trust relationships can be represented as directed edges.
- Incoming edges represent people who trust a node.
- Outgoing edges represent people trusted by a node.
- A single score array can represent the difference between degrees.
- The town judge must have a score of `n - 1`.
- We do not need to construct an adjacency list.
- The solution runs in linear time relative to the input size.
