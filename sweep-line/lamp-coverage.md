# 扫描线：统计恰好一盏灯覆盖的点和找最靠左的最大覆盖点

每盏灯由 `[center, radius]` 表示，照亮整数闭区间 `[center - radius, center + radius]`。给定至少一盏灯，考虑两个问题：

1. 有多少个整数坐标恰好被一盏灯照亮？
2. 被最多盏灯照亮的坐标中，最小的是哪个？

## 共同做法：记录覆盖数的变化

对闭区间 `[L, R]`，在 `L` 记录 `+1`，在 `R + 1` 记录 `-1`。因为 `R` 仍被照亮，所以覆盖数从下一个整数开始减少。`map` 会合并同一个坐标上的变化，并按坐标升序遍历。先把所有灯的变化记完，再扫一遍。

例如 `center = 1, radius = 3` 时，变化点是 `-2` 和 `5`。被照亮的是 `-2` 到 `4`，共 `5 - (-2) = 7` 个点。

| 要计算什么 | 用哪一刻的 `cur` | 为什么 |
| --- | --- | --- |
| 上一段恰好一盏灯覆盖的点数 | 应用当前变化前 | 此时 `cur` 对应 `[prev, x)`，这一段有 `x - prev` 个整数 |
| 当前坐标是否刷新最大覆盖数 | 应用当前变化后 | 此时 `cur` 是 `x` 处的覆盖数，也适用于下一次变化前的整段 |

统计上一段时，如果先执行 `cur += delta`，就会用 `x` 处的覆盖数判断 `[prev, x)`。例如扫到 `5` 时，提前减一会把覆盖数降为 `0`，于是漏掉前面的 7 个点。找最靠左的最大覆盖点时，用严格大于 `>` 更新答案，平局就保留先遇到的较小坐标。

## C++17

```cpp
#include <map>
#include <vector>

using namespace std;

map<long long, int> buildChanges(const vector<vector<int>>& lamps) {
    map<long long, int> changes;
    for (const auto& lamp : lamps) {
        long long center = lamp[0];
        long long radius = lamp[1];
        ++changes[center - radius];
        --changes[center + radius + 1];
    }
    return changes;
}

long long countExactlyOne(const vector<vector<int>>& lamps) {
    const auto changes = buildChanges(lamps);
    long long ans = 0;
    long long prev = changes.begin()->first;
    int cur = 0;

    for (const auto& [x, delta] : changes) {
        if (cur == 1) {
            ans += x - prev;
        }
        cur += delta;
        prev = x;
    }
    return ans;
}

long long leftmostMaxCoverage(const vector<vector<int>>& lamps) {
    const auto changes = buildChanges(lamps);
    long long pos = changes.begin()->first;
    int cur = 0;
    int maxCoverage = 0;

    for (const auto& [x, delta] : changes) {
        cur += delta;
        if (cur > maxCoverage) {
            maxCoverage = cur;
            pos = x;
        }
    }
    return pos;
}
```

例如 `lamps = {{-2, 3}, {2, 3}, {2, 1}}`，恰好被一盏灯照亮的坐标有 `6` 个，最大覆盖数为 `3`，最靠左的最大覆盖点是 `1`。若 `lamps = {{-2, 1}, {2, 1}}`，两个区间的最大覆盖数都是 `1`，所以第二题返回 `-3`。

每盏灯最多贡献两个变化点。两题各需 `O(n log n)` 时间和 `O(n)` 额外空间。坐标、两坐标之差和总点数用 `long long`。
