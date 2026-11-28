# 寻找局部峰值

给定整数数组 `rawData` 和正整数 `localArea`。从下标 `i` 向左、向右各走最多 `localArea` 步，两边都必须逐步严格下降。靠近边界时走到数组末端即可。按升序返回所有满足条件的下标。

## 两趟扫描记录连续步数

取 `localArea = 2`。在 `[4, 3, 11, 5, 2]` 中，`11` 是窗口最大值，但往左走是 `11 → 3 → 4`，第二步升了，所以它不是局部峰值。需要比较的是每一对相邻数字。

- `up[i]` 是从左边走到 `i` 为止，连续上升的步数。若 `rawData[i] > rawData[i - 1]`，则 `up[i] = up[i - 1] + 1`。
- `down[i]` 是从 `i` 出发向右连续下降的步数。若 `rawData[i] > rawData[i + 1]`，则 `down[i] = down[i + 1] + 1`。从右往左填表，保证先算出 `down[i + 1]`。
- 左边需要 `min(localArea, i)` 步，右边需要 `min(localArea, n - 1 - i)` 步。两边的连续步数都够，就收录 `i`。

## C++17

```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    vector<int> findLocalMaxima(vector<int>& rawData, int localArea) {
        int n = static_cast<int>(rawData.size());
        vector<int> up(n, 0), down(n, 0);

        for (int i = 1; i < n; ++i) {
            if (rawData[i] > rawData[i - 1]) {
                up[i] = up[i - 1] + 1;
            }
        }

        for (int i = n - 2; i >= 0; --i) {
            if (rawData[i] > rawData[i + 1]) {
                down[i] = down[i + 1] + 1;
            }
        }

        vector<int> ans;
        for (int i = 0; i < n; ++i) {
            int leftNeeded = min(localArea, i);
            int rightNeeded = min(localArea, n - 1 - i);
            if (up[i] >= leftNeeded && down[i] >= rightNeeded) {
                ans.push_back(i);
            }
        }
        return ans;
    }
};
```

时间复杂度为 `O(n)`，额外空间为 `O(n)`，不计返回数组。

## 容易踩的坑

- 相邻值要从 `rawData` 取。`up` 和 `down` 存的是步数，初始值都是零。
- 两个条件都写 `>`。算 `down` 时，循环从右往左，记录的方向仍然是从 `i` 往右下降。相等会打断连续段，例如 `[5, 5]` 没有峰值。
- `10 → 4 → 3` 是两步，不是三步。`[2, 10, 4, 3]` 在 `localArea = 2` 时返回 `[1]`，因为 `10` 左边只有一步，右边有两步。只有一个元素时，两边都要求零步，所以返回 `[0]`。
- 也可以从左到右扫一趟。开始下降时记住候选峰值和左侧连续上升步数，再数右侧连续下降步数。比较只涉及紧邻的两个值，用计数器就能记录连续段的长度。
