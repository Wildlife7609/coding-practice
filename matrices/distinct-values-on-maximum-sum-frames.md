# 最大边框和的不同数字之和

## 题意

在矩阵中枚举所有连续的 `k × k` 正方形，只对最外一圈的格子求和。边框和最高的正方形获胜，并列第一的全部保留。把所有获胜边框上的数字放进同一个集合，对集合求和。

例如，矩阵为 `[[1, 2, 0], [3, 2, 4]]` 且 `k = 2` 时，左框的分数是 `1 + 2 + 3 + 2 = 8`，右框的分数是 `2 + 0 + 2 + 4 = 8`。两框并列，边框数字合并去重后是 `{0, 1, 2, 3, 4}`，返回 `10`。

## 枚举边框

以每个合法的左上角为起点，顺时针扫描上、右、下、左四条边。上边包含两个角，右边跳过右上角，下边跳过右下角，左边跳过剩下的两个左侧角。这样 `k = 1` 时只有上边循环运行一次。

扫描每个格子时，把值加到当前边框和，同时插入当前集合。发现更高分时清空旧的获胜集合。如果当前分等于更新后的最高分，就把当前集合合并进获胜集合。

## C++17 实现

```cpp
#include <climits>
#include <set>
#include <vector>
using namespace std;

class Solution {
public:
    long long sumDistinctWinningFrameValues(vector<vector<int>>& matrix, int frameSize) {
        long long bestSum = LLONG_MIN;
        set<int> winners;
        int rows = matrix.size(), cols = matrix[0].size();

        for (int top = 0; top <= rows - frameSize; ++top) {
            for (int left = 0; left <= cols - frameSize; ++left) {
                int bottom = top + frameSize - 1;
                int right = left + frameSize - 1;
                long long borderSum = 0;
                set<int> values;

                for (int col = left; col <= right; ++col) {
                    borderSum += matrix[top][col];
                    values.insert(matrix[top][col]);
                }
                for (int row = top + 1; row <= bottom; ++row) {
                    borderSum += matrix[row][right];
                    values.insert(matrix[row][right]);
                }
                for (int col = right - 1; col >= left; --col) {
                    borderSum += matrix[bottom][col];
                    values.insert(matrix[bottom][col]);
                }
                for (int row = bottom - 1; row > top; --row) {
                    borderSum += matrix[row][left];
                    values.insert(matrix[row][left]);
                }

                if (borderSum > bestSum) {
                    bestSum = borderSum;
                    winners.clear();
                }
                if (borderSum == bestSum) {
                    winners.insert(values.begin(), values.end());
                }
            }
        }

        long long answer = 0;
        for (int value : winners) {
            answer += value;
        }
        return answer;
    }
};
```

## 容易踩的坑

- **左上角重复累加**。最后一段用 `row > top`，因为上边已经加过左上角。集合虽然会去重，边框分数仍可能算错。
- **全负数边框**。每个格子最小为 `-10^9`，四个这样的格子组成的 `2 × 2` 边框和是 `-4 × 10^9`。用 `LLONG_MIN` 初始化最高分，边框和与答案都用 `long long`。
- **先按格子求和，再按数值去重**。边框分数包含重复值。最后跨所有并列获胜的方框去重，并对获胜集合求和。

设矩阵有 `R` 行、`C` 列，方框数为 `F = (R - k + 1) * (C - k + 1)`。每个边框访问 `O(k)` 个格子，使用 `set` 时总时间为 `O(F * k * log(R * C + 1))`，额外空间为 `O(R * C)`。
