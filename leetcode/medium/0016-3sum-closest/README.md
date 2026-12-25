# 3Sum Closest

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

You are given an integer array `nums` of length `n` and an integer `target`.

Find three integers at **distinct indices** in `nums` such that the sum is **closest** to `target`.

Return the sum of the three integers.

You may assume that each input would have **exactly** one solution.

 

Original
Python3
 **Example 1:** 

```
Input: nums = [-1,2,1,-4], target = 1
Output: 2
Explanation: The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).

```

 **Example 2:** 

```
Input: nums = [0,0,0], target = 1
Output: 0
Explanation: The sum that is closest to the target is 0. (0 + 0 + 0 = 0).

```

 

 **Constraints:** 

- `3 <= nums.length <= 500`
- `-1000 <= nums[i] <= 1000`
- `-104 <= target <= 104`

## Solution

**Language:** Python  
**Runtime:** 389 ms (beats 49.64%)  
**Memory:** 19.1 MB (beats 67.82%)  
**Submitted:** 2026-12-25T08:50:25.747Z  

```py

class Solution:
    def threeSumClosest(self, nums: List[int], target: int) -> int:
        nums.sort()
        n = len(nums)
        closest_sum = nums[0] + nums[1] + nums[2]

        for i in range(n - 2):
            left = i + 1
            right = n - 1

            while left < right:
                curr_sum = nums[i] + nums[left] + nums[right]

                # Exact match
                if curr_sum == target:
                    return curr_sum

                # Update closest sum
                if abs(curr_sum - target) < abs(closest_sum - target):
                    closest_sum = curr_sum

                # Adjust pointers
                if curr_sum < target:
                    left += 1
                else:
                    right -= 1

        return closest_sum

```

---

[View on LeetCode](https://leetcode.com/problems/3sum-closest/)