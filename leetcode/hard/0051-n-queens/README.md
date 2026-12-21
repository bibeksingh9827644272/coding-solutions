# N-Queens

![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red)

## Problem

The **n-queens** puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other.

Given an integer `n`, return *all distinct solutions to the **n-queens puzzle***. You may return the answer in **any order**.

Each solution contains a distinct board configuration of the n-queens' placement, where `'Q'` and `'.'` both indicate a queen and an empty space, respectively.

 

Original
Python3
 **Example 1:** 

```
Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
Explanation: There exist two distinct solutions to the 4-queens puzzle as shown above

```

 **Example 2:** 

```
Input: n = 1
Output: [["Q"]]

```

 

 **Constraints:** 

- `1 <= n <= 9`

## Solution

**Language:** Python  
**Runtime:** 7 ms (beats 92.77%)  
**Memory:** 19.5 MB (beats 59.60%)  
**Submitted:** 2026-12-21T02:25:49.571Z  

```py

class Solution:
    def solveNQueens(self, n: int) -> list[list[str]]:
        ans = []
        board = [["."] * n for _ in range(n)]

        col = [False] * n
        diag1 = [False] * (2 * n - 1)
        diag2 = [False] * (2 * n - 1)

        def solve(row):
            if row == n:
                ans.append(["".join(r) for r in board])
                return

            for c in range(n):
                d1 = row - c + n - 1
                d2 = row + c

                if col[c] or diag1[d1] or diag2[d2]:
                    continue

                board[row][c] = "Q"
                col[c] = diag1[d1] = diag2[d2] = True

                solve(row + 1)

                board[row][c] = "."
                col[c] = diag1[d1] = diag2[d2] = False

        solve(0)
        return ans

```

---

[View on LeetCode](https://leetcode.com/problems/n-queens/)