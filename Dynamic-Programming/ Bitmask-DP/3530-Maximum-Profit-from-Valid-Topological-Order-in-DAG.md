# 3530. Maximum Profit from Valid Topological Order in DAG

## Problem Information

- **Difficulty:** Hard
- **Language:** C++
- **Primary Topic:** Bitmask DP
- **Secondary Topics:** Graph, DAG, Topological Sorting, State Compression
- **Problem Link:** [LeetCode 3530](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)

---

## 1. Problem Statement

Given a Directed Acyclic Graph (DAG) containing `n` nodes, each node has an associated score.

We must process all nodes in a valid topological order.

For every directed edge `u → v`, node `u` must be processed before node `v`.

The profit contributed by each node is:

\[
Profit = Score[node] \times Position
\]

Positions are 1-indexed.

Our objective is to maximize the total profit.

---

## 2. Example

### Input

```cpp
n = 3;
edges = {{0, 1}, {0, 2}};
score = {1, 6, 3};
```

### Graph Representation

```mermaid
graph TD
    A["0 (Score = 1)"] --> B["1 (Score = 6)"]
    A --> C["2 (Score = 3)"]
```

Node `1` and node `2` depend on node `0`.

Therefore, node `0` must be processed first.

### Possible Order 1: [0, 1, 2]

| Node | Score | Position | Profit |
|------|-------|----------|--------|
| 0 | 1 | 1 | 1 |
| 1 | 6 | 2 | 12 |
| 2 | 3 | 3 | 9 |
| **Total** | | | **22** |

### Possible Order 2: [0, 2, 1]

| Node | Score | Position | Profit |
|------|-------|----------|--------|
| 0 | 1 | 1 | 1 |
| 2 | 3 | 2 | 6 |
| 1 | 6 | 3 | 18 |
| **Total** | | | **25** |

### Output

```text
25
```

---

## 3. Initial Observations

- Higher-scoring nodes benefit from larger positions.
- Dependencies restrict the processing order.
- Multiple valid topological orders can exist.
- Different valid orders can produce different profits.
- We need the maximum profit, not just a valid ordering.

---

## 4. Why Not Normal Topological Sorting?

Topological sorting gives us a valid ordering of a DAG.

However, it does not guarantee the maximum profit.

Even a greedy approach that selects the smallest available score first can fail.

### Counterexample

```cpp
edges = {{1, 2}};
score = {2, 3, 10};
```

Initially, nodes `0` and `1` are available.

#### Greedy Order: [0, 1, 2]

```text
Profit = (2 × 1) + (3 × 2) + (10 × 3)
       = 2 + 6 + 30
       = 38
```

#### Better Order: [1, 2, 0]

```text
Profit = (3 × 1) + (10 × 2) + (2 × 3)
       = 3 + 20 + 6
       = 29
```

In this particular example, the greedy order is better.

However, consider:

```cpp
edges = {{1, 2}};
score = {4, 5, 100};
```

Greedy order `[0, 1, 2]`:

```text
4 × 1 + 5 × 2 + 100 × 3 = 314
```

Better order `[1, 0, 2]`:

```text
5 × 1 + 4 × 2 + 100 × 3 = 313
```

A genuine counterexample is:

```cpp
edges = {{1, 2}, {2, 3}};
score = {4, 5, 1, 100};
```

Greedy order `[0, 1, 2, 3]`:

```text
4 × 1 + 5 × 2 + 1 × 3 + 100 × 4 = 417
```

Order `[1, 2, 0, 3]`:

```text
5 × 1 + 1 × 2 + 4 × 3 + 100 × 4 = 419
```

Therefore, greedy selection does not always produce the optimal answer.

We need to explore different valid choices.

---

## 5. Brute Force Approach

Generate every possible valid topological ordering.

For each ordering:

1. Calculate the profit.
2. Compare it with the maximum profit.
3. Return the maximum.

### Time Complexity

In the worst case, there are no dependencies.

The number of possible orderings is:

\[
n!
\]

This is too expensive for larger inputs.

---

## 6. Optimized Approach — Bitmask DP

### Key Insight

We do not need to remember the entire processing order.

We only need to remember:

- Which nodes have been processed.
- The maximum profit obtained for that processed subset.

Consider two valid orders:

```text
Order A: 0 → 1 → 2
Order B: 1 → 0 → 2
```

Both produce the same processed set:

```text
{0, 1, 2}
```

Although their accumulated profits may differ, their future choices are identical.

Therefore, we can discard the smaller profit and retain only the maximum.

This is the fundamental idea behind our DP solution.

---

## 7. State Compression Using Bitmasking

We represent processed nodes using the bits of an integer.

- `0` → Node not processed.
- `1` → Node already processed.

For `n = 4`:

```text
Node:     3  2  1  0
Mask:     0  1  0  1
```

```text
Mask = 0101
```

This means:

- Node 0: Processed
- Node 1: Not processed
- Node 2: Processed
- Node 3: Not processed

Decimal representation:

\[
0101_2 = 5
\]

Instead of maintaining a separate array for every state, we use a single integer.

---

## 8. Representing Dependencies

We maintain a prerequisite mask for every node.

```cpp
vector<int> pre(n, 0);
```

### Definition

```text
pre[v] = Bitmask of all direct prerequisites of node v.
```

For every edge:

```text
u → v
```

Node `u` must be processed before node `v`.

We represent this dependency using:

```cpp
pre[v] |= (1 << u);
```

### Example

```cpp
edges = {{0, 1}, {0, 2}, {1, 2}};
```

```mermaid
graph LR
    A[0] --> B[1]
    A --> C[2]
    B --> C
```

Initially:

```text
pre[0] = 000
pre[1] = 000
pre[2] = 000
```

### Edge 0 → 1

```cpp
pre[1] |= (1 << 0);
```

```text
000
001
---
001
```

### Edge 0 → 2

```cpp
pre[2] |= (1 << 0);
```

```text
000
001
---
001
```

### Edge 1 → 2

```cpp
pre[2] |= (1 << 1);
```

```text
001
010
---
011
```

### Final Prerequisite Array

| Node | Mask | Prerequisites |
|------|------|---------------|
| 0 | 000 | None |
| 1 | 001 | 0 |
| 2 | 011 | 0, 1 |

### Implementation

```cpp
vector<int> pre(n, 0);

for (const auto& e : edges) {
    pre[e[1]] |= (1 << e[0]);
}
```

---

## 9. Understanding Bitwise Operations

### 9.1. Left Shift (`<<`)

Used to create a mask containing a single set bit.

```cpp
1 << v
```

| Expression | Binary | Decimal |
|------------|--------|---------|
| `1 << 0` | 0001 | 1 |
| `1 << 1` | 0010 | 2 |
| `1 << 2` | 0100 | 4 |
| `1 << 3` | 1000 | 8 |

---

### 9.2. Checking Whether a Node Is Processed

```cpp
(s >> v) & 1
```

Suppose:

```text
s = 0101
v = 2
```

Right shift by two positions:

```text
0101 >> 2 = 0001
```

Perform AND:

```text
0001
0001
----
0001
```

The result is `1`, meaning node `2` is already processed.

If the result is `0`, the node has not been processed.

---

### 9.3. Checking Whether All Prerequisites Are Satisfied

This is the most important condition in the solution.

```cpp
(s & pre[v]) == pre[v]
```

Where:

- `s` = Currently processed nodes.
- `pre[v]` = Required prerequisites of node `v`.

#### Case 1: All prerequisites are satisfied

```text
s      = 0111
pre[v] = 0011
```

Perform AND:

```text
  0111
& 0011
------
  0011
```

Since:

```text
0011 == 0011
```

All prerequisites are satisfied.

#### Case 2: A prerequisite is missing

```text
s      = 0101
pre[v] = 0011
```

Perform AND:

```text
  0101
& 0011
------
  0001
```

Since:

```text
0001 != 0011
```

Node `1` has not been processed.

Therefore, the current node cannot be processed.

### Why Does This Work?

Bitwise AND retains only the bits present in both masks.

If every prerequisite bit is present in the processed mask, the result must equal the prerequisite mask.

---

### 9.4. Adding a Node to the Processed Set

```cpp
t = s | (1 << v);
```

Suppose:

```text
s = 0101
v = 1
```

Create a single-bit mask:

```text
1 << 1 = 0010
```

Perform OR:

```text
  0101
| 0010
------
  0111
```

New state:

```text
t = 0111
```

Node `1` has now been processed.

---

### 9.5. Counting Processed Nodes

```cpp
__builtin_popcount(s)
```

This function counts the number of set bits.

| Mask | Processed Nodes | Count |
|------|-----------------|-------|
| 0000 | None | 0 |
| 0001 | 0 | 1 |
| 0101 | 0, 2 | 2 |
| 0111 | 0, 1, 2 | 3 |
| 1111 | 0, 1, 2, 3 | 4 |

Since positions are 1-indexed:

```cpp
int pos = __builtin_popcount(s) + 1;
```

For example:

```text
s = 0101

Processed nodes = 2
Next position = 3
```

---

## 10. Defining the DP State

```cpp
vector<int> f(1 << n, -1);
```

### State Definition

\[
f[s] = \text{Maximum profit achievable for processed set }s
\]

Where `s` is the bitmask representing processed nodes.

For `n = 3`, we have:

\[
2^3 = 8
\]

possible states.

| Decimal | Binary | Processed Nodes |
|---------|--------|-----------------|
| 0 | 000 | None |
| 1 | 001 | 0 |
| 2 | 010 | 1 |
| 3 | 011 | 0, 1 |
| 4 | 100 | 2 |
| 5 | 101 | 0, 2 |
| 6 | 110 | 1, 2 |
| 7 | 111 | 0, 1, 2 |

Not every state is reachable because of dependencies.

### Why Initialize with -1?

```cpp
vector<int> f(1 << n, -1);
```

`-1` represents an unreachable state.

For example, if node `1` depends on node `0`, the state `010` cannot be reached legally.

### Base Case

```cpp
f[0] = 0;
```

When no nodes have been processed, the total profit is zero.

---

## 11. DP Transition

For every reachable state `s`, try to process every node `v`.

A node can be processed only if:

1. It has not already been processed.
2. All its prerequisites have been processed.

### Eligibility Condition

```cpp
if (((s >> v) & 1) ||
    (s & pre[v]) != pre[v]) {
    continue;
}
```

### Condition 1

```cpp
((s >> v) & 1)
```

Checks whether node `v` is already processed.

### Condition 2

```cpp
(s & pre[v]) != pre[v]
```

Checks whether any prerequisite is missing.

### Why Use Logical OR (`||`)?

We skip the node if either condition is true.

| Already Processed | Dependencies Satisfied | Action |
|-------------------|------------------------|--------|
| Yes | Yes | Skip |
| Yes | No | Skip |
| No | No | Skip |
| No | Yes | Process |

### Generate the Next State

```cpp
int t = s | (1 << v);
```

### Calculate the New Profit

```cpp
int profit = f[s] + pos * score[v];
```

### Update the DP State

```cpp
f[t] = max(f[t], profit);
```

### Mathematical Recurrence

\[
t = s \;|\; (1 \ll v)
\]

\[
pos = \operatorname{popcount}(s)+1
\]

\[
\boxed{f[t] = \max(f[t], f[s]+pos \times score[v])}
\]

We use `max()` because multiple valid orders can reach the same state with different profits.

---

## 12. Complete C++ Solution

```cpp
class Solution {
public:
    int maxProfit(int n, vector<vector<int>>& edges,
                  vector<int>& score) {

        // Store prerequisite mask for every node.
        vector<int> pre(n, 0);

        for (const auto& e : edges) {
            pre[e[1]] |= (1 << e[0]);
        }

        // f[s] = maximum profit for processed set s.
        vector<int> f(1 << n, -1);

        // Base case: no nodes processed.
        f[0] = 0;

        // Iterate through all possible states.
        for (int s = 0; s < (1 << n); ++s) {

            // Skip unreachable states.
            if (f[s] == -1) {
                continue;
            }

            // Position of the next node.
            int pos = __builtin_popcount(s) + 1;

            // Try every node.
            for (int v = 0; v < n; ++v) {

                // Skip if already processed
                // or prerequisites are missing.
                if (((s >> v) & 1) ||
                    (s & pre[v]) != pre[v]) {
                    continue;
                }

                // Add node v to the processed set.
                int t = s | (1 << v);

                // Update maximum profit.
                f[t] = max(f[t],
                           f[s] + pos * score[v]);
            }
        }

        // All nodes have been processed.
        return f.back();
    }
};
```

---

## 13. Detailed Dry Run

### Input

```cpp
n = 3;
edges = {{0, 1}, {0, 2}};
score = {1, 6, 3};
```

### Step 1: Construct Prerequisite Masks

```text
pre[0] = 000
pre[1] = 001
pre[2] = 001
```

### Step 2: Initialize DP

```text
f = [0, -1, -1, -1, -1, -1, -1, -1]
```

---

### Step 3: Process State s = 0

```text
s = 000
f[s] = 0
pos = 1
```

#### Try Node 0

```text
Already processed? No

Dependencies:
000 & 000 = 000

Eligible: Yes
```

```text
t = 000 | 001
  = 001
```

```text
f[1] = max(-1, 0 + 1 × 1)
     = 1
```

#### Try Node 1

```text
s      = 000
pre[1] = 001

000 & 001 = 000
```

```text
000 != 001
```

Skip because node `0` is missing.

#### Try Node 2

```text
s      = 000
pre[2] = 001

000 & 001 = 000
```

Skip because node `0` is missing.

### DP After State 0

```text
f = [0, 1, -1, -1, -1, -1, -1, -1]
```

---

### Step 4: Process State s = 1

```text
s = 001
f[s] = 1
pos = 2
```

Node `0` has already been processed.

#### Try Node 0

Already processed. Skip.

#### Try Node 1

```text
s      = 001
pre[1] = 001

001 & 001 = 001
```

All prerequisites are satisfied.

```text
t = 001 | 010
  = 011
```

```text
f[3] = max(-1, 1 + 2 × 6)
     = 13
```

#### Try Node 2

```text
s      = 001
pre[2] = 001

001 & 001 = 001
```

All prerequisites are satisfied.

```text
t = 001 | 100
  = 101
```

```text
f[5] = max(-1, 1 + 2 × 3)
     = 7
```

### DP After State 1

```text
f = [0, 1, -1, 13, -1, 7, -1, -1]
```

---

### Step 5: Process State s = 2

```text
s = 010
f[s] = -1
```

This state is unreachable.

```cpp
if (f[s] == -1) continue;
```

Skip this state.

---

### Step 6: Process State s = 3

```text
s = 011
f[s] = 13
pos = 3
```

Processed nodes:

```text
{0, 1}
```

Only node `2` remains.

#### Try Node 2

```text
s      = 011
pre[2] = 001

011 & 001 = 001
```

Eligible.

```text
t = 011 | 100
  = 111
```

```text
f[7] = max(-1, 13 + 3 × 3)
     = 22
```

Currently, the maximum profit for the complete state is `22`.

However, we have not explored every possible ordering yet.

---

### Step 7: Process State s = 4

```text
s = 100
f[s] = -1
```

Unreachable. Skip.

---

### Step 8: Process State s = 5

```text
s = 101
f[s] = 7
pos = 3
```

Processed nodes:

```text
{0, 2}
```

Only node `1` remains.

#### Try Node 1

```text
s      = 101
pre[1] = 001

101 & 001 = 001
```

Eligible.

```text
t = 101 | 010
  = 111
```

Calculate the new profit:

```text
newProfit = 7 + 3 × 6
          = 25
```

Update:

```cpp
f[7] = max(22, 25);
```

```text
f[7] = 25
```

---

### Remaining States

```text
s = 6 → Unreachable
s = 7 → All nodes processed
```

### Final DP Array

| State | Binary | Maximum Profit |
|-------|--------|----------------|
| 0 | 000 | 0 |
| 1 | 001 | 1 |
| 2 | 010 | -1 |
| 3 | 011 | 13 |
| 4 | 100 | -1 |
| 5 | 101 | 7 |
| 6 | 110 | -1 |
| 7 | 111 | 25 |

### Final Answer

\[
\boxed{25}
\]

---

## 14. DP State Transition Visualization

```mermaid
graph TD
    A["000 | Profit = 0"]
    B["001 | Profit = 1"]
    C["011 | Profit = 13"]
    D["101 | Profit = 7"]
    E["111 | Profit = 25"]

    A -->|"Node 0: +1"| B
    B -->|"Node 1: +12"| C
    B -->|"Node 2: +6"| D
    C -->|"Node 2: +9"| E
    D -->|"Node 1: +18"| E
```

Both paths reach the same final state.

```text
Path 1: 0 → 1 → 2 = 22
Path 2: 0 → 2 → 1 = 25
```

DP retains the maximum profit.

---

## 15. Why Can We Iterate Through Masks in Increasing Order?

```cpp
for (int s = 0; s < (1 << n); ++s)
```

Whenever we add an unprocessed node:

```cpp
t = s | (1 << v);
```

The new state is always greater than the current state.

For example:

```text
s = 0011 (3)

Add node 2:

t = 0011 | 0100
  = 0111 (7)
```

Therefore:

\[
t > s
\]

Every transition moves forward.

By the time we process a state, all possible transitions into that state have already been considered.

We do not need recursion or a separate topological sorting algorithm.

---

## 16. Why Do We Return f.back()?

```cpp
return f.back();
```

The final state represents all nodes being processed.

For `n = 3`:

```text
1 << 3 = 8

Last index = 8 - 1 = 7

7 = 111
```

For `n = 4`:

```text
1 << 4 = 16

Last index = 16 - 1 = 15

15 = 1111
```

Therefore:

\[
\boxed{FinalState = (1 \ll n)-1}
\]

Both are equivalent:

```cpp
return f.back();
```

```cpp
return f[(1 << n) - 1];
```

---

## 17. Why Is This DP Approach Correct?

### Optimal Substructure

Suppose two different valid orders reach the same processed set.

```text
Order A → Profit 20
Order B → Profit 25
```

Both have:

- The same remaining nodes.
- The same satisfied prerequisites.
- The same next processing position.

Their future possibilities are identical.

Therefore, keeping the state with profit `25` is always at least as good as keeping the state with profit `20`.

This is why we use:

```cpp
f[t] = max(f[t], newProfit);
```

### Correctness Proof

1. Initially, `f[0] = 0` correctly represents the empty ordering.
2. A transition only processes an unprocessed node whose prerequisites are satisfied.
3. Therefore, every generated ordering is valid.
4. Every possible valid ordering can be generated through these transitions.
5. Taking the maximum profit for each state preserves the optimal solution.
6. The full mask contains the maximum profit among all valid topological orderings.

Hence, the algorithm returns the optimal answer.

---

## 18. Complexity Analysis

### Time Complexity

Building prerequisite masks:

\[
O(E)
\]

Number of possible states:

\[
2^n
\]

For each state, we iterate through all `n` nodes.

\[
O(n \times 2^n)
\]

Total:

\[
\boxed{O(E+n \times 2^n)}
\]

### Space Complexity

Prerequisite array:

\[
O(n)
\]

DP array:

\[
O(2^n)
\]

Total:

\[
\boxed{O(2^n)}
\]

### Growth of Bitmask States

| Nodes | Possible States |
|-------|-----------------|
| 5 | 32 |
| 10 | 1,024 |
| 15 | 32,768 |
| 18 | 262,144 |
| 20 | 1,048,576 |
| 25 | 33,554,432 |

Bitmask DP is suitable when the number of elements is small enough to enumerate subsets.

---

## 19. Common Mistakes

### Mistake 1: Checking Only One Prerequisite

Incorrect:

```cpp
if (s & pre[v])
```

This only checks whether at least one prerequisite has been processed.

Correct:

```cpp
if ((s & pre[v]) == pre[v])
```

This checks whether all prerequisites have been processed.

---

### Mistake 2: Forgetting the 1-Based Position

Incorrect:

```cpp
int pos = __builtin_popcount(s);
```

Correct:

```cpp
int pos = __builtin_popcount(s) + 1;
```

---

### Mistake 3: Processing Unreachable States

Always include:

```cpp
if (f[s] == -1) continue;
```

Otherwise, invalid processing sequences could contribute to the answer.

---

### Mistake 4: Overwriting the Maximum Profit

Incorrect:

```cpp
f[t] = f[s] + pos * score[v];
```

Correct:

```cpp
f[t] = max(f[t], f[s] + pos * score[v]);
```

Multiple paths can reach the same state.

---

### Mistake 5: Reversing the Dependency

For an edge:

```text
u → v
```

Correct:

```cpp
pre[v] |= (1 << u);
```

Incorrect:

```cpp
pre[u] |= (1 << v);
```

---

## 20. Reusable Bitmask DP Template

```cpp
int total = 1 << n;

vector<int> dp(total, -1);
dp[0] = 0;

for (int mask = 0; mask < total; ++mask) {

    if (dp[mask] == -1)
        continue;

    int pos = __builtin_popcount(mask) + 1;

    for (int v = 0; v < n; ++v) {

        // Already selected.
        if ((mask >> v) & 1)
            continue;

        // Check prerequisites.
        if ((mask & pre[v]) != pre[v])
            continue;

        int nextMask = mask | (1 << v);

        dp[nextMask] = max(dp[nextMask],
                           dp[mask] + pos * score[v]);
    }
}

return dp[total - 1];
```

---

## 21. Revision Cheat Sheet

| Concept | Code |
|---------|------|
| Total states | `1 << n` |
| Create a single bit | `1 << v` |
| Check selected node | `(mask >> v) & 1` |
| Add a node | `mask \| (1 << v)` |
| Remove a selected node | `mask ^ (1 << v)` |
| Count selected nodes | `__builtin_popcount(mask)` |
| Check all prerequisites | `(mask & pre[v]) == pre[v]` |
| Final state | `(1 << n) - 1` |
| Unreachable state | `-1` |

---

## 22. Pattern Recognition

Think about Bitmask DP when:

- The number of elements is small.
- The problem involves selecting or processing elements.
- The order of processing matters.
- The state can be represented by a subset.
- Different processing orders can reach the same subset.
- We need to maximize or minimize an objective.

---

## 23. Revision Questions

Try answering these without looking at the solution.

1. Why do we need Bitmask DP instead of normal topological sorting?
2. What does `pre[v]` represent?
3. Why do we use bitwise OR when constructing prerequisites?
4. How does `(s & pre[v]) == pre[v]` check dependencies?
5. Why do we check whether a node is already processed?
6. Why do we use `__builtin_popcount(s) + 1`?
7. Why is `f[0] = 0`?
8. Why do we initialize other states with `-1`?
9. Why do we use `max()` during the transition?
10. Why is iterating through masks in increasing order valid?
11. Why is the time complexity O(n × 2^n)?
12. Why does the final mask contain all set bits?

---

## 24. Similar LeetCode Problems

| Problem | Difficulty | Pattern |
|---------|------------|---------|
| [464. Can I Win](https://leetcode.com/problems/can-i-win/) | Medium | Bitmask DP |
| [526. Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/) | Medium | Subset DP |
| [698. Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | Medium | Bitmask DP |
| [1434. Number of Ways to Wear Different Hats](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/) | Hard | Bitmask DP |
| [1723. Find Minimum Time to Finish All Jobs](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/) | Hard | Subset DP |
| [1799. Maximize Score After N Operations](https://leetcode.com/problems/maximize-score-after-n-operations/) | Hard | Bitmask DP |
| [1986. Minimum Number of Work Sessions](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) | Medium | Bitmask DP |
| [2050. Parallel Courses III](https://leetcode.com/problems/parallel-courses-iii/) | Hard | DAG DP |

---

## 25. Final Mental Model

```text
Current State
     |
     v
Choose an unprocessed node
     |
     v
Check prerequisites
     |
     v
Calculate contribution
     |
     v
Generate next state
     |
     v
Update maximum profit
```

### Most Important Insight

> We do not need to remember the entire processing order. We only need to remember which nodes have been processed and the maximum profit achieved for that subset.

---

## 26. Revision Tracker

- [x] Solved the problem
- [ ] Revise after 1 day
- [ ] Revise after 3 days
- [ ] Revise after 7 days
- [ ] Revise after 15 days
- [ ] Revise after 30 days
- [ ] Solve again without looking at the code
- [ ] Implement the recursive memoization approach

---

## 27. Key Takeaways

- A bitmask can represent a subset of nodes.
- DP stores the best answer for each processed subset.
- Bitwise AND checks whether all prerequisites are satisfied.
- Bitwise OR adds a node to the processed set.
- Popcount determines the current processing position.
- Multiple valid topological orders can reach the same DP state.
- We only retain the maximum profit for each state.
- Standard topological sorting alone does not solve the optimization problem.
