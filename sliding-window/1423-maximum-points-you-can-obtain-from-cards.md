# LeetCode 1423. Maximum Points You Can Obtain from Cards

- 原题分类：固定长度滑动窗口 · 两端取牌
- 变式分类：前缀和 · 枚举一端并维护另一端的最大前缀和

[LeetCode 题目](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)

## 原题：恰好取 k 张

从数组两端取牌。固定左端取 `i` 张后，右端必须取 `k - i` 张。先取最右边的 `k` 张，然后每轮移除右侧已选牌中最靠左的一张，并从左端加入下一张。这样就比较了全部 `k + 1` 种分配。

把数组首尾相接看，右端后缀接左端前缀，组成一个长度始终为 `k` 的窗口。窗口每次移动一格，只需更新一张进、一张出。

```python
from typing import List


class Solution:
    def maxScore(self, cardPoints: List[int], k: int) -> int:
        n = len(cardPoints)
        score = sum(cardPoints[i] for i in range(n - k, n))
        best = score

        for left_count in range(1, k + 1):
            score -= cardPoints[n - k + left_count - 1]
            score += cardPoints[left_count - 1]
            best = max(best, score)

        return best
```

时间复杂度为 **O(k)**，额外空间复杂度为 **O(1)**。初始化逐项求和，避免切片复制。

## 变式：元素可正可负，最多取 k 张

仍从两端取牌，允许取 0 张，且 `0 <= k <= len(cards)`。固定右端取 `r` 张后，左端可以取 0 到 `k - r` 张。记 `L[i]` 为最左边 `i` 张的和，`R[r]` 为最右边 `r` 张的和。此时的最优分数是 `R[r] + max(L[0], ..., L[k - r])`，其中 `L[0] = 0`。

让 `r` 从 `k` 递减到 0。每少取一张右端牌，左端上限就增加 1。新的候选只有一个前缀和，因此用 `best_left = max(best_left, left_sum)` 即可维护最大值。左右两端合计最多取 `k` 张，所以不会重叠。

```python
def max_score_at_most_k(cards: List[int], k: int) -> int:
    n = len(cards)
    right_sum = sum(cards[i] for i in range(n - k, n))
    left_sum = 0
    best_left = 0
    best = right_sum

    for left_limit in range(1, k + 1):
        right_sum -= cards[n - k + left_limit - 1]
        left_sum += cards[left_limit - 1]
        best_left = max(best_left, left_sum)
        best = max(best, right_sum + best_left)

    return best
```

例如 `cards = [5, -100, -100, 4]`，`k = 3`。取左边 1 张和右边 1 张得到 9。右边固定取 1 张时，左侧上限是 2，但最佳左前缀只取 1 张。全为负数时，结果是 0。

时间复杂度为 **O(k)**，额外空间复杂度为 **O(1)**。
