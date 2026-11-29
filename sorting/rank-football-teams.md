# Rank Football Teams（足球队排名）

## 题意

四个数组分别记录每支球队的胜场、平局、进球和失球。同一个下标代表同一支球队。按积分降序、净胜球降序、原下标升序排名，返回前两名的原下标。

- 积分为 `3 * wins[i] + draws[i]`。
- 净胜球为 `scored[i] - conceded[i]`。

## 思路

把每支球队的 `{积分, 净胜球, 原下标}` 存成一行。比较器依次比较三项，上一项相同才看下一项。排序后取前两行的第三项。

## C++17 实现

```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    std::vector<int> rankTeams(std::vector<int>& wins, std::vector<int>& draws,
                               std::vector<int>& scored, std::vector<int>& conceded) {
        int n = wins.size();
        std::vector<std::vector<long long>> teams;

        for (int i = 0; i < n; ++i) {
            teams.push_back({3LL * wins[i] + draws[i],
                             1LL * scored[i] - conceded[i], i});
        }

        std::sort(teams.begin(), teams.end(), [](const auto& a, const auto& b) {
            if (a[0] != b[0]) return a[0] > b[0];
            if (a[1] != b[1]) return a[1] > b[1];
            return a[2] < b[2];
        });

        return {(int)teams[0][2], (int)teams[1][2]};
    }
};
```

## 容易踩的坑

- **每次插入一整行**。外层 `vector` 的元素是 `vector<long long>`，所以用 `push_back({积分, 净胜球, 原下标})`。如果一开始用 `teams(n)` 建好行，就用 `teams[i] = {...}` 填充。
- **计算积分时就用 64 位**。积分最多是 40 亿。`3LL * wins[i]` 先把乘法提升到 `long long`，后续加法也用 64 位。
- **返回时显式转换下标**。行里的下标也是 `long long`，而 `return {...}` 用列表初始化构造 `vector<int>`，其中的运行时值需要显式转换。原下标最多是 `99,999`，因此这里用 `(int)` 或 `static_cast<int>` 都安全。

时间复杂度为 `O(n log n)`，额外空间复杂度为 `O(n)`。
