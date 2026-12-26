# 3842. Toggle Light Bulbs

**Difficulty:** Easy  
**Topic:** Mathematics, Parity, Frequency Counting  
**Language:** C++  
**Problem:** [LeetCode 3842](https://leetcode.com/problems/toggle-light-bulbs/)

## Problem Statement

You are given an integer array `bulbs` containing values between 1 and 100.

Initially, all 100 light bulbs are switched OFF.

For every element `bulbs[i]`:
- If the bulb is OFF, switch it ON.
- If the bulb is ON, switch it OFF.

Return all bulb numbers that remain ON in ascending order.

## Example

**Input:**
```text
bulbs = [10, 30, 20, 10]
```

**Output:**
```text
[20, 30]
```

## Approach: Parity and Frequency Counting

### Intuition

Instead of maintaining the state of every bulb, we can count how many times each bulb is toggled.

The final state depends entirely on whether its frequency is odd or even.

| Frequency | Final State |
|-----------|-------------|
| 0 | OFF |
| 1 | ON |
| 2 | OFF |
| 3 | ON |
| 4 | OFF |
| 5 | ON |

### Mathematical Observation

Every two toggles cancel each other.

- If `frequency % 2 == 0`, the bulb remains OFF.
- If `frequency % 2 != 0`, the bulb remains ON.

Therefore, we only need to return bulb numbers having an odd frequency.

## Dry Run

**Input:** `[10, 30, 20, 10]`

### Step 1: Count frequencies

| Bulb Number | Frequency |
|-------------|-----------|
| 10 | 2 |
| 20 | 1 |
| 30 | 1 |

### Step 2: Check parity

| Bulb | Frequency | Parity | State |
|------|-----------|--------|-------|
| 10 | 2 | Even | OFF |
| 20 | 1 | Odd | ON |
| 30 | 1 | Odd | ON |

### Step 3: Collect bulbs with odd frequencies

**Final Answer:** `[20, 30]`

## Algorithm

1. Create a frequency array of size 101, initialized to zero.
2. Traverse the input array.
3. Increment the frequency of each bulb.
4. Traverse the frequency array from 1 to 100.
5. If the frequency is odd, add the bulb number to the result.
6. Return the result.

## C++ Solution

```cpp
class Solution {
public:
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        vector<int> arr(101, 0);

        for (int i = 0; i < bulbs.size(); i++) {
            arr[bulbs[i]]++;
        }

        vector<int> ans;

        for (int i = 0; i < 101; i++) {
            if (arr[i] != 0) {
                if (arr[i] % 2 != 0) {
                    ans.push_back(i);
                }
            }
        }

        return ans;
    }
};
```

## Complexity Analysis

Let:
- N = Size of the input array.
- K = Maximum bulb number (100).

### Time Complexity: O(N + K) = O(N)

- Counting frequencies: O(N).
- Traversing the frequency array: O(100).

Since K is constant, the overall time complexity is O(N).

### Space Complexity: O(1)

The frequency array always contains 101 elements, regardless of the input size.

The output array is excluded from auxiliary space complexity.

## Key Takeaways

- Understanding mathematical parity.
- Using frequency counting.
- Using modulo to determine odd and even frequencies.
- Using fixed-size arrays for bounded input values.
- Avoiding unnecessary sorting.
