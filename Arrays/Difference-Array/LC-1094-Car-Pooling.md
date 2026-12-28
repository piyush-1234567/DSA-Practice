# LC 1094 - Car Pooling

**Difficulty:** Medium  
**Pattern:** Difference Array + Prefix Sum  
**Problem:** [LeetCode 1094](https://leetcode.com/problems/car-pooling/)

## Intuition

Each trip contains `[passengers, from, to]`.

Instead of updating every location between `from` and `to`,
we use a difference array to update only the boundaries.

- At `from`, add passengers.
- At `to`, remove passengers.
- Calculate the running prefix sum to track passengers.
- If the passenger count exceeds capacity, return `false`.

## Approach

### 1. Build the Difference Array

For every trip:

- `diff[from] += passengers`
- `diff[to] -= passengers`

Passengers are dropped off at the destination, so the
destination is excluded from the active range.

### 2. Running Prefix Sum

Traverse the difference array using a counter.

- `count += diff[i]`
- If `count > capacity`, return `false`.
- Otherwise, return `true` after traversal.

No separate prefix sum array is required.

## C++ Solution

```cpp
class Solution {
public:
    bool carPooling(vector<vector<int>>& trips, int capacity) {
        vector<int> diff(1001, 0);

        // Build difference array
        for (auto& trip : trips) {
            diff[trip[1]] += trip[0];
            diff[trip[2]] -= trip[0];
        }

        // Running prefix sum
        int count = 0;

        for (int i = 0; i < 1001; i++) {
            count += diff[i];

            if (count > capacity) {
                return false;
            }
        }

        return true;
    }
};
```

## Dry Run

**Input:** `trips = [[2,1,5],[3,3,7]], capacity = 4`

| Location | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|----------|---|---|---|---|---|---|---|---|
| Diff | 0 | 2 | 0 | 3 | 0 | -2 | 0 | -3 |
| Count | 0 | 2 | 2 | 5 | 5 | 3 | 3 | 0 |

At location `3`, the passenger count becomes `5`.

Since `5 > 4`, return `false`.

**Output:** `false`

## Complexity Analysis

Let T be the number of trips and M be the maximum location.

- **Time Complexity:** O(T + M)
- **Space Complexity:** O(M)

Since M is bounded by 1000, auxiliary space is effectively O(1).

## Key Takeaways

- Difference arrays enable O(1) range updates.
- Prefix sums reconstruct the actual values.
- A running counter eliminates the need for a prefix sum array.
- Use this pattern when multiple ranges overlap.
