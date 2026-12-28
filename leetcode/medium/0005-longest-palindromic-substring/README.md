# Longest Palindromic Substring

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Given a string `s`, return *the longest* *palindromic* *substring* in `s`.

 

Original
Python3
 **Example 1:** 

```
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.

```

 **Example 2:** 

```
Input: s = "cbbd"
Output: "bb"

```

 

 **Constraints:** 

- `1 <= s.length <= 1000`
- `s` consist of only digits and English letters.

## Solution

**Language:** Python  
**Runtime:** 246 ms (beats 76.72%)  
**Memory:** 19.2 MB (beats 34.90%)  
**Submitted:** 2026-12-28T08:02:51.642Z  

```py

class Solution:
    def longestPalindrome(self, s: str) -> str:
        start = 0
        end = 0

        def expand(left, right):
            while left >= 0 and right < len(s) and s[left] == s[right]:
                left -= 1
                right += 1

            return left + 1, right - 1

        for i in range(len(s)):
            # Odd length palindrome
            l1, r1 = expand(i, i)

            # Even length palindrome
            l2, r2 = expand(i, i + 1)

            if r1 - l1 > end - start:
                start, end = l1, r1

            if r2 - l2 > end - start:
                start, end = l2, r2

        return s[start:end + 1]

```

---

[View on LeetCode](https://leetcode.com/problems/longest-palindromic-substring/)