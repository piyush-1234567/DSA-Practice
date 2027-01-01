# 35. Search Insert Position

- **Difficulty:** Easy
- **Topic:** Binary Search
- **Time Complexity:** O(log n)
- **Space Complexity:** O(1)

## Problem Statement

Given a sorted array of distinct integers and a target:

- Return the index of the target if it exists.
- Otherwise, return the index where it should be inserted to maintain sorted order.

## Examples

| Array | Target | Output |
|-------|--------|--------|
| [1,3,5,6] | 5 | 2 |
| [1,3,5,6] | 2 | 1 |
| [1,3,5,6] | 7 | 4 |
| [1,3,5,6] | 0 | 0 |

## Approach: Binary Search

Since the array is already sorted, we can use binary search.

### Algorithm

1. Initialize `low = 0` and `high = n - 1`.
2. Calculate the middle index.
3. If `nums[mid] == target`, return `mid`.
4. If `nums[mid] < target`, search the right half.
5. Otherwise, search the left half.
6. If the target is not found, return `low`.

## C++ Solution

```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int low = 0, high = nums.size() - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                return mid;
            }
            else if (nums[mid] < target) {
                low = mid + 1;
            }
            else {
                high = mid - 1;
            }
        }

        return low;
    }
};
```

## Dry Run

**Input:** `nums = [1,3,5,6], target = 2`

### Iteration 1

- low = 0
- high = 3
- mid = 1
- nums[mid] = 3

Since 3 > 2:

`high = mid - 1 = 0`

### Iteration 2

- low = 0
- high = 0
- mid = 0
- nums[mid] = 1

Since 1 < 2:

`low = mid + 1 = 1`

### Loop ends

- low = 1
- high = 0

**Output:** `1`

The target should be inserted at index 1.

## Why Do We Return `low`?

When the target is not found, binary search ends with:

`low > high`

At this point, `low` represents the correct insertion position.

- All elements before `low` are smaller than the target.
- All elements from `low` onward are greater than the target.

### Visual Example

```text
Index:    0   1   2   3
Array:   [1,  3,  5,  6]

Target = 2

Insert between 1 and 3.

Result:  [1,  2,  3,  5,  6]
              ^
           Index 1
```

## Complexity Analysis

- **Time Complexity:** O(log n)
  - The search space is reduced by half in every iteration.
- **Space Complexity:** O(1)
  - Only a few variables are used.

## Key Takeaways

- Binary search can find both an element and its insertion position.
- When the target is absent, `low` gives the insertion index.
- Use `low + (high - low) / 2` to avoid integer overflow.

## LeetCode Link

https://leetcode.com/problems/search-insert-position/
