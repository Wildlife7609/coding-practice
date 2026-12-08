# LeetCode 1052. Grumpy Bookstore Owner

- 分类为固定长度滑动窗口。

[LeetCode 题目](https://leetcode.com/problems/grumpy-bookstore-owner/)

## 怎么想到 base + best

先问自己一个问题：如果今天完全不用技能，有多少顾客会满意？把全天 `grumpy[i] == 0` 的顾客加起来，得到 `base`。这些顾客无论技能放在哪里都会满意，所以换窗口时，`base` 始终一样。

再问：如果现在选定一个窗口，哪些顾客会因为这次选择，从不满意变成满意？只有窗口内原本 `grumpy[i] == 1` 的顾客。窗口可以跨过老板心情好的分钟，那些分钟的新增人数是 0。

| 这一分钟的状态 | 计入全天的 `base` | 如果在窗口内，新增多少 |
| --- | --- | --- |
| `grumpy[i] == 0` | `customers[i]` | 0 |
| `grumpy[i] == 1` | 0 | `customers[i]` |

每个窗口的最终满意人数都等于同一个 `base` 加上各自的新增人数。因此，比较窗口时只需要比较新增人数。用 `gain` 记录当前窗口增加的人数，`best` 记录所有窗口中最大的增量，最后返回 `base + best`。

## 用失败用例检查窗口到底该求什么

给定 `customers = [4, 10, 10]`、`grumpy = [1, 1, 0]`，技能持续 2 分钟。最后一分钟有 10 位顾客本来就满意，所以 `base = 10`。

| 选中的分钟 | 窗口内顾客总数 | 技能带来的新增满意人数 | 全天满意人数 |
| --- | --- | --- | --- |
| 前两分钟 | 14 | 4 + 10 = 14 | 24 |
| 后两分钟 | 20 | 10 + 0 = 10 | 20 |

直接找顾客总数最大的窗口会选后两分钟。最后一分钟的 10 人对两个选择都有贡献，算进窗口的新增人数会高估后两分钟的收益。

## Python 实现

`customers[i] * grumpy[i]` 是技能覆盖第 `i` 分钟时的新增人数。先算第一个完整窗口，再每次加入右端的增量、减去移出左端的增量，更新 `best`。

```python
class Solution:
    def maxSatisfied(self, customers: list[int], grumpy: list[int], minutes: int) -> int:
        n = len(customers)
        base = sum(customers[i] for i in range(n) if grumpy[i] == 0)

        gain = sum(customers[i] * grumpy[i] for i in range(minutes))
        best = gain

        for right in range(minutes, n):
            outgoing = right - minutes
            gain += customers[right] * grumpy[right]
            gain -= customers[outgoing] * grumpy[outgoing]
            best = max(best, gain)

        return base + best
```

时间复杂度为 **O(n)**，额外空间复杂度为 **O(1)**。

遇到「只能选一段，改变原来的结果」的题，可以先算不做操作时的结果，再找每个候选窗口会改变哪些项。这样就能看出窗口里应该累加什么。
