# 2262. Total Appeal of A String

- **Difficulty:** Hard
- **Platform:** LeetCode
- **Topics:** Hash Map, String, Contribution Technique
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

## Problem Statement

Calculate the sum of distinct characters across all substrings of a given string.

## Approach: Contribution Technique

Instead of generating every substring, calculate how many substrings each character occurrence contributes to.

For every index `i`:

- `prev` = previous occurrence of `s[i]`, or -1.
- `i - prev` = possible starting positions.
- `n - i` = possible ending positions.

### Formula

```cpp
contribution = (i - prev) * (n - i);
```

## Dry Run

String: `abbca`

| Index | Character | Previous | Contribution |
|-------|-----------|----------|--------------|
| 0 | a | -1 | 5 |
| 1 | b | -1 | 8 |
| 2 | b | 1 | 3 |
| 3 | c | -1 | 8 |
| 4 | a | 0 | 4 |

**Total = 28**

## C++ Solution

```cpp
class Solution {
public:
    long long appealSum(string s) {
        int n = s.size();
        unordered_map<char, int> last;
        long long c = 0;

        for (int i = 0; i < n; i++) {
            long long prev = -1;

            if (last.count(s[i])) {
                prev = last[s[i]];
            }

            c += (i - prev) * (n - i);
            last[s[i]] = i;
        }

        return c;
    }
};
```

## Complexity Analysis

- **Time:** O(n)
- **Space:** O(26) = O(1)

## Key Learning

When a problem asks for the sum across all substrings, consider calculating individual contributions instead of generating every substring.

## Submission Result

- **Status:** Accepted
- **Runtime:** 0 ms
```
