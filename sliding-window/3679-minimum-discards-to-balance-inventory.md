# LeetCode 3679. Minimum Discards to Balance Inventory

- 分类为固定长度滑动窗口，维护窗口内各类物品的频次。

[LeetCode 题目](https://leetcode.com/problems/minimum-discards-to-balance-inventory/)

## 怎么想到记录是否保留

先把 `freq[x]` 的含义写清楚：最近 `w` 天里，类型为 `x` 且被保留的物品有多少件。窗口按日期向前走。即使当天丢弃了物品，这一天也占窗口里的一个位置。

写到移出左端时，问自己：**第 `i - w` 天进窗口时，给计数加过多少？** 如果那天保留了物品，贡献是 1，滑出去就减 1。如果那天丢弃了物品，贡献是 0，滑出去就跳过。只看 `arrivals[i - w]` 能知道当天来了什么，却看不出当天的决定，所以用 `kept` 记下来。

## 用小例子看出错误

给定 `arrivals = [1, 1, 1, 1]`、`w = 2`、`m = 1`。

| 日期 | 今天滑出窗口的是谁 | 今天的决定 |
| --- | --- | --- |
| 1 | 无 | 保留 |
| 2 | 无 | 已有第 1 天的物品，丢弃 |
| 3 | 第 1 天，当时保留了，所以减 1 | 保留 |
| 4 | 第 2 天，当时丢弃了，所以跳过 | 已有第 3 天的物品，丢弃 |

如果第 4 天把第 2 天的物品也减掉，就会把第 3 天仍在窗口里的那件物品误减掉，最终只算出 1 次丢弃。正确答案是 2。

## Python 实现

每天先移出过期日的贡献。此时窗口内已经处理过的物品都满足上限，今天的到货只会影响自己的类型。如果该类型已有 `m` 件，今天这件必须丢弃。否则就保留，更新频次和当天的记录。

```python
class Solution:
    def minArrivalsToDiscard(self, arrivals: list[int], w: int, m: int) -> int:
        freq = {}
        kept = [False] * len(arrivals)
        discards = 0

        for day, item in enumerate(arrivals):
            outgoing = day - w
            if outgoing >= 0 and kept[outgoing]:
                freq[arrivals[outgoing]] -= 1

            count = freq.get(item, 0)
            if count == m:
                discards += 1
            else:
                freq[item] = count + 1
                kept[day] = True

        return discards
```

时间复杂度为 **O(n)**，额外空间复杂度为 **O(n)**，其中 `n = len(arrivals)`。
