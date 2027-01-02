# 1796. Second Largest Digit in a String

- **Difficulty:** Easy
- **Topic:** String, Two Variables
- **Platform:** LeetCode
- **Problem Link:** https://leetcode.com/problems/second-largest-digit-in-a-string/

## Problem Statement

Given an alphanumeric string `s`, return the second largest numerical digit that appears in `s`, or `-1` if it does not exist.

## Examples

**Example 1**
- Input: `s = "dfa12321afd"`
- Output: `2`
- Explanation: The distinct digits are [1, 2, 3]. The second largest is 2.

**Example 2**
- Input: `s = "abc1111"`
- Output: `-1`
- Explanation: There is only one distinct digit.

## Approach: Track Two Maximums

Maintain two variables:

- `maxi`: Largest digit.
- `secondMaxi`: Second largest distinct digit.

Initialize both to `-1`.

### Algorithm

1. Traverse the string.
2. Check whether the character is a digit using `isdigit()`.
3. Convert the character into an integer using `s[i] - '0'`.
4. If the digit is greater than `maxi`:
   - Move `maxi` to `secondMaxi`.
   - Update `maxi`.
5. Otherwise, if the digit is greater than `secondMaxi` and smaller than `maxi`, update `secondMaxi`.
6. Return `secondMaxi`.

## Dry Run

Input: `s = "dfa12321afd"`

| Digit | maxi | secondMaxi |
|-------|------|------------|
| Initial | -1 | -1 |
| 1 | 1 | -1 |
| 2 | 2 | 1 |
| 3 | 3 | 2 |
| 2 | 3 | 2 |
| 1 | 3 | 2 |

**Final Answer:** `2`

## C++ Solution

```cpp
class Solution {
public:
    int secondHighest(string s) {
        int maxi = -1;
        int secondMaxi = -1;

        for (int i = 0; i < s.size(); i++) {
            if (isdigit(s[i])) {
                int a = s[i] - '0';

                if (a > maxi) {
                    secondMaxi = maxi;
                    maxi = a;
                }
                else if (a > secondMaxi && a < maxi) {
                    secondMaxi = a;
                }
            }
        }

        return secondMaxi;
    }
};
```

## Complexity Analysis

- **Time Complexity:** O(n) — Single traversal.
- **Space Complexity:** O(1) — Constant extra space.

## Key Takeaways

- Track multiple maximum values without sorting.
- Use `isdigit()` to identify numerical characters.
- Use `s[i] - '0'` to convert a digit character into an integer.
- Ignore duplicate maximum values.

## Edge Cases

| Input | Output |
|-------|--------|
| `"abc"` | -1 |
| `"1111"` | -1 |
| `"99a8"` | 8 |
| `"012345"` | 4 |
| `"00a1"` | 0 |

## Revision Note

Whenever a problem asks for the second largest distinct element, consider maintaining two maximum variables instead of sorting.
```
