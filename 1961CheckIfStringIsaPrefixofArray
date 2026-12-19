# 1961. Check If String Is a Prefix of Array

**Difficulty:** Easy  
**Topics:** Array, String, Two Pointers

## 1. Problem Understanding

Given a string `s` and an array of strings `words`, determine whether concatenating the first `k` words produces exactly `s`.

### Example

```text
Input:
s = "iloveleetcode"
words = ["i", "love", "leetcode", "apples"]

Output: true
```

## 2. Approach

Instead of creating a new concatenated string, we directly compare each character with `s` using an index `i`.

- Initialize `i = 0`.
- Traverse each word and its characters.
- Return `false` if a character mismatches or exceeds the length of `s`.
- Increment `i` after every successful match.
- Return `true` if the entire string matches after completing a word.
- Otherwise, return `false`.

## 3. Dry Run

| Current Word | Matched String | Index (i) |
|--------------|----------------|-----------|
| i | i | 1 |
| love | ilove | 5 |
| leetcode | iloveleetcode | 13 |

Since `i == s.size()`, return `true` without processing `"apples"`.

## 4. C++ Solution

```cpp
class Solution {
public:
    bool isPrefixString(string s, vector<string>& words) {
        int i = 0;

        for (string &word : words) {
            for (char c : word) {
                if (i >= s.size() || s[i] != c)
                    return false;
                i++;
            }

            if (i == s.size())
                return true;
        }

        return false;
    }
};
```

## 5. Complexity Analysis

- **Time Complexity:** O(n), where n is the length of `s`.
- **Auxiliary Space Complexity:** O(1).

Although we use nested loops, each character is compared at most once.

## 6. Key Takeaway

Nested loops do not necessarily imply O(n²) complexity. The total number of operations determines the actual time complexity.
