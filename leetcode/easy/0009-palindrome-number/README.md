# Palindrome Number

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given an integer `x`, return `true` if `x` is a  **palindrome**, and `false` otherwise.

 

Original
Python3
 **Example 1:** 

```
Input: x = 121
Output: true
Explanation: 121 reads as 121 from left to right and from right to left.

```

 **Example 2:** 

```
Input: x = -121
Output: false
Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.

```

 **Example 3:** 

```
Input: x = 10
Output: false
Explanation: Reads 01 from right to left. Therefore it is not a palindrome.

```

 

 **Constraints:** 

- -231 <= x <= 231 - 1

 

 **Follow up:**  Could you solve it without converting the integer to a string?

## Solution

**Language:** Python  
**Runtime:** 18 ms (beats 23.47%)  
**Memory:** 19.2 MB (beats 63.74%)  
**Submitted:** 2026-11-30T15:01:29.328Z  

```py

class Solution:
    def isPalindrome(self, a: int) -> bool:
        if a < 0:
            return False

        original = a
        reverse = 0

        while a > 0:
            digit = a % 10
            reverse = reverse * 10 + digit
            a //= 10

        return original == reverse

```

---

[View on LeetCode](https://leetcode.com/problems/palindrome-number/)