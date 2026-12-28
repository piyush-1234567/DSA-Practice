# LeetCode 3964 - Minimum Lights to Illuminate a Road

## Pattern
- Difference Array
- Prefix Sum
- Greedy

## Approach

### 1. Difference Array
For every existing bulb with radius `lights[i]`, calculate its
illuminated range:

- `left = max(0, i - lights[i])`
- `right = min(n - 1, i + lights[i])`

Mark the range using:
- `diff[left] += 1`
- `diff[right + 1] -= 1`

### 2. Prefix Sum
Calculate the prefix sum of the difference array to determine
how many existing bulbs illuminate each position.

- `0` → Dark position.
- `> 0` → Illuminated position.

### 3. Greedy
Traverse the array from right to left.

- If a position is dark, add a new bulb at `max(0, i - 1)`.
- The new bulb covers up to three consecutive positions.
- Skip the covered positions and continue scanning.

## C++ Solution

```cpp
class Solution {
public:
    int minLights(vector<int>& lights) {
        int n = lights.size();
        vector<int> diff(n + 1, 0);

        // Mark illumination ranges
        for (int i = 0; i < n; i++) {
            if (lights[i] > 0) {
                int left = max(0, i - lights[i]);
                int right = min(n - 1, i + lights[i]);

                diff[left]++;
                diff[right + 1]--;
            }
        }

        // Calculate prefix sum
        vector<int> prefixSum(n, 0);
        prefixSum[0] = diff[0];

        for (int i = 1; i < n; i++) {
            prefixSum[i] = prefixSum[i - 1] + diff[i];
        }

        // Greedily place new bulbs
        int count = 0;

        for (int i = n - 1; i >= 0; i--) {
            if (prefixSum[i] == 0) {
                count++;
                i -= 2;
            }
        }

        return count;
    }
};
```

## Dry Run

**Input:** `[0, 0, 0, 2, 0]`

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|-------|---|---|---|---|---|---|
| Lights | 0 | 0 | 0 | 2 | 0 | - |
| Diff | 0 | 1 | 0 | 0 | 0 | -1 |
| Prefix Sum | 0 | 1 | 1 | 1 | 1 | - |

- Existing bulb illuminates indices `1–4`.
- Index `0` is dark.
- Add one new bulb.

**Output:** `1`

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Key Takeaway

Use a difference array for efficient range updates,
prefix sum to reconstruct coverage, and greedy
to minimize additional bulbs.
