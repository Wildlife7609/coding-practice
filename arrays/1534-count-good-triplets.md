# LeetCode 1534 · 统计好三元组

[力扣题目](https://leetcode.cn/problems/count-good-triplets/)

给定数组 `arr` 和三个距离限制 `a`、`b`、`c`，统计满足 `i < j < k` 的三元组数量。其中 `arr[i]` 与 `arr[j]` 的距离至多为 `a`，`arr[j]` 与 `arr[k]` 的距离至多为 `b`，`arr[i]` 与 `arr[k]` 的距离至多为 `c`。

## 思路

三层循环直接检查每组下标，时间复杂度为 `O(n^3)`，额外空间为 `O(1)`。题目最多有 100 个元素，直接枚举就能通过。

用频率数组和前缀和可以省掉一层循环。枚举 `j` 和 `k`，先检查 `abs(arr[j] - arr[k]) <= b`。满足后，`arr[i]` 必须落在 `[arr[j] - a, arr[j] + a]` 和 `[arr[k] - c, arr[k] + c]` 的交集中。

每次移动 `j`，把 `arr[j - 1]` 加进频率数组。此时数组只统计 `j` 左边的元素，因此查到的每一次出现都对应一个合法的 `i < j`。设交集截到实际值域后的端点为 `lo` 和 `hi`，用两次前缀和相减即可得到该区间内的元素数量。交集为空时跳过。

代码用 `value - min_value` 把最小值映射到下标 0，因此也可以处理含负数但值域较窄的数组。

## Python

```python
from itertools import accumulate
from typing import List


class Solution:
    def countGoodTriplets(self, arr: List[int], a: int, b: int, c: int) -> int:
        min_value = min(arr)
        max_value = max(arr)
        freq = [0] * (max_value - min_value + 1)
        answer = 0

        for j in range(1, len(arr) - 1):
            freq[arr[j - 1] - min_value] += 1
            prefix = list(accumulate(freq, initial=0))

            for k in range(j + 1, len(arr)):
                if abs(arr[j] - arr[k]) > b:
                    continue

                lo = max(min_value, arr[j] - a, arr[k] - c)
                hi = min(max_value, arr[j] + a, arr[k] + c)
                if lo <= hi:
                    answer += prefix[hi - min_value + 1] - prefix[lo - min_value]

        return answer
```

## C++

```cpp
#include <algorithm>
#include <cstdlib>
#include <vector>

class Solution {
public:
    int countGoodTriplets(std::vector<int>& arr, int a, int b, int c) {
        auto [min_it, max_it] = std::minmax_element(arr.begin(), arr.end());
        const int min_value = *min_it;
        const int max_value = *max_it;
        const int width = max_value - min_value + 1;
        const int n = static_cast<int>(arr.size());
        std::vector<int> freq(width, 0);
        std::vector<int> prefix(width + 1, 0);
        int answer = 0;

        for (int j = 1; j < n - 1; ++j) {
            ++freq[arr[j - 1] - min_value];
            for (int value = 0; value < width; ++value) {
                prefix[value + 1] = prefix[value] + freq[value];
            }

            for (int k = j + 1; k < n; ++k) {
                if (std::abs(arr[j] - arr[k]) > b) {
                    continue;
                }

                const int lo = std::max({min_value, arr[j] - a, arr[k] - c});
                const int hi = std::min({max_value, arr[j] + a, arr[k] + c});
                if (lo <= hi) {
                    answer += prefix[hi - min_value + 1] - prefix[lo - min_value];
                }
            }
        }

        return answer;
    }
};
```

## 复杂度

令 `V = max(arr) - min(arr) + 1`。每次移动 `j` 花 `O(V)` 重建前缀和，每对 `(j, k)` 的查询花 `O(1)`。总时间为 `O(nV + n^2)`，额外空间为 `O(V)`。原题的 `V` 至多为 1001。
