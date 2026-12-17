---
title: 35. Search Insert Position
subtitle: Accepted on the first try...kinda
date: 2026-12-17
kind: leetcode
difficulty: Easy
problem: https://leetcode.com/problems/search-insert-position/
tags: [binary search, arrays]
---

## The problem

Given a sorted array of distinct numbers and a target, return the target's index. If it isn't there, return the index where it *would* go to keep the array sorted. For `[1, 3, 5, 6]`, target `5` gives `2`, target `2` gives `1`, and target `7` gives `4`.

The catch is in the last line: **the algorithm must run in O(log n).**

## My first answer

I walked through the array from the left. The first number that's equal to or bigger than the target is exactly where the target is, or where it should go. If I never find one, the target belongs at the end.

```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int size = nums.size();

        for(int i = 0; i < size; i++){
            if(nums[i] == target)
                return i;

            if(nums[i] > target)
                return i;
        }

        return size;
    }
};
```

Accepted on the first submission, which surprised me.

## Why I wasn't really done

Then I reread the problem. My loop can check *every* element, for example when the target is bigger than everything, so it's **O(n)**, not O(log n). Sigh...😔

## Complexity

| | Time | Space |
|---|---|---|
| Linear scan | O(n) | O(1) |

 ## What I learned

- **"Accepted" doesn't always mean "done."** Read the constraints again after it passes.
- **"Sorted" plus "O(log n)" almost always means binary search.**

