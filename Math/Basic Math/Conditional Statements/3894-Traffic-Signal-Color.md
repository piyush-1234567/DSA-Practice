# 3894. Traffic Signal Color

**Difficulty:** Easy  
**Language:** C++  
**Topic:** Conditional Statements

## Problem Statement

Given an integer `timer` representing the remaining time in seconds
on a traffic signal, determine its current color.

### Conditions

| Timer | Signal Color |
|-------|--------------|
| timer == 0 | Green |
| timer == 30 | Orange |
| 30 < timer <= 90 | Red |
| Otherwise | Invalid |

## Examples

### Example 1
**Input:** `timer = 60`  
**Output:** `"Red"`

**Explanation:** Since 30 < 60 <= 90, the signal is Red.

### Example 2
**Input:** `timer = 5`  
**Output:** `"Invalid"`

**Explanation:** The timer does not satisfy any valid condition.

## Approach

### Using Conditional Statements

1. Check if `timer == 0`, return `"Green"`.
2. Check if `timer == 30`, return `"Orange"`.
3. Check if `timer > 30 && timer <= 90`, return `"Red"`.
4. Otherwise, return `"Invalid"`.

Since there are only a fixed number of conditions, we can
solve this problem using an if-else ladder.

## C++ Solution

```cpp
class Solution {
public:
    string trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        }
        else if (timer == 30) {
            return "Orange";
        }
        else if (timer > 30 && timer <= 90) {
            return "Red";
        }

        return "Invalid";
    }
};
```

## Dry Run

| Timer | Condition Satisfied | Output |
|-------|---------------------|--------|
| 0 | timer == 0 | Green |
| 30 | timer == 30 | Orange |
| 60 | 30 < timer <= 90 | Red |
| 90 | 30 < timer <= 90 | Red |
| 5 | None | Invalid |
| 91 | None | Invalid |

## Complexity Analysis

- **Time Complexity: O(1)**  
  At most three conditional checks are performed.

- **Space Complexity: O(1)**  
  No additional data structures or variable-sized memory
  allocations are required.

## Key Takeaways

- Understanding conditional statements.
- Handling boundary values.
- Using logical AND (`&&`) to check ranges.
- Providing a default return value.
