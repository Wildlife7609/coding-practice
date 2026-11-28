# 至少包含 k 对相同水果的子数组

## 题意

给定数组 `fruits` 和整数 `k >= 1`，求有多少个连续子数组能配出至少 `k` 对相同水果。每对使用两个值相同的下标，同一个子数组里的每个下标最多用一次。不同子数组可以重叠，并各自独立配对。

一种水果出现 `count` 次时，贡献 `count / 2` 对（整数除法）。例如三个相同水果只能配一对，四个相同水果可以配两对。

## 为什么达标后移动左边界

固定起点 `left`。如果 `right` 是第一个让 `[left..right]` 达标的终点，那么更靠右的终点也都合法，因为往窗口里添加水果只会保留或增加配对数。终点可以是 `right, right + 1, ..., n - 1`，因此一次加上 `n - right`。

这样就数完了以当前 `left` 开头的所有合法子数组。移动左边界去处理下一个起点，可以避免之后再数一遍。移除左端水果也只会保留或减少配对数，所以新起点无需回头检查更早的终点。如果当前 `right` 仍然达标，就在 `while` 里继续数下一个起点。

以 `fruits = [0, 1, 0, 1, 0]`、`k = 2` 为例：

| 窗口 | 配对数 | 操作 |
| --- | --- | --- |
| `[0..2]` | 1 | 右端继续向右。 |
| `[0..3]` | 2 | 一次数完 `[0..3]` 和 `[0..4]`，然后移除下标 0。 |
| `[1..3]` | 1 | 右端继续向右。 |
| `[1..4]` | 2 | 数入 `[1..4]`，然后移除下标 1。 |

答案是 3。

## C++17 实现

添加水果后，新频次为偶数就增加一对，例如 `1 → 2`。移除水果前，旧频次为偶数就减少一对，例如 `4 → 3`。

```cpp
#include <unordered_map>
#include <vector>

class Solution {
public:
    long long countFruitPairSubarrays(std::vector<int>& fruits, int k) {
        int n = static_cast<int>(fruits.size());
        std::unordered_map<int, int> count;
        int left = 0;
        int pairs = 0;
        long long ans = 0;

        for (int right = 0; right < n; ++right) {
            int fruit = fruits[right];
            if (++count[fruit] % 2 == 0) {
                ++pairs;
            }

            while (pairs >= k) {
                ans += n - right;

                int removed = fruits[left];
                if (count[removed] % 2 == 0) {
                    --pairs;
                }
                --count[removed];
                ++left;
            }
        }

        return ans;
    }
};
```

- 加入时用 `++count[fruit]` 检查新频次。如果用后置 `++`，第一次遇到水果时会把旧频次 0 当作凑成一对。
- 一个右端点可能让多个起点同时达标，所以这里用 `while`。例如 `[1, 2, 2]`、`k = 1` 时，右端点 2 同时让 `[0..2]` 和 `[1..2]` 达标。
- 答案用 `long long`。当数组有 100,000 个相同值且 `k = 1` 时，所有长度至少为 2 的子数组都达标，答案为 4,999,950,000。

两个指针各向右移动至多 `n` 次。哈希表操作平均为常数时间，因此平均时间复杂度为 `O(n)`，额外空间复杂度为 `O(d)`，其中 `d` 是数组中不同水果值的个数。
