# 矩阵边框逐层排序

## 题意

给定矩形整数矩阵，将每一圈的数字分别升序排序。从该圈的左上角开始，按上、右、下、左的顺时针顺序读取和写回。处理完外圈后，继续向内，直到四条边围不出任何格子。

## 顺时针遍历

| 边 | 遍历范围 | 避免重复 |
| --- | --- | --- |
| 上边 | 列从 `left` 到 `right` | 包含两个上角 |
| 右边 | 行从 `top + 1` 到 `bottom` | 跳过右上角 |
| 下边 | 列从 `right - 1` 到 `left` | 跳过右下角。只有一行时跳过整条下边 |
| 左边 | 行从 `bottom - 1` 向上到 `top + 1` | 跳过两个左角。只有一列时跳过整条左边 |

每一圈先收集数字，排序后用同一套循环写回。最后将 `top` 和 `left` 加一，将 `bottom` 和 `right` 减一。

## C++17 实现

```cpp
#include <algorithm>
#include <vector>
using namespace std;

class Solution {
public:
    vector<vector<int>> sortMatrixBorderLayers(vector<vector<int>>& matrix) {
        int n = matrix.size(), m = matrix[0].size();
        int top = 0, bottom = n - 1, left = 0, right = m - 1;

        while (top <= bottom && left <= right) {
            vector<int> edge;
            for (int col = left; col <= right; ++col) {
                edge.push_back(matrix[top][col]);
            }
            for (int row = top + 1; row <= bottom; ++row) {
                edge.push_back(matrix[row][right]);
            }
            if (top < bottom) {
                for (int col = right - 1; col >= left; --col) {
                    edge.push_back(matrix[bottom][col]);
                }
            }
            if (left < right) {
                for (int row = bottom - 1; row > top; --row) {
                    edge.push_back(matrix[row][left]);
                }
            }

            sort(edge.begin(), edge.end());

            int k = 0;
            for (int col = left; col <= right; ++col) {
                matrix[top][col] = edge[k++];
            }
            for (int row = top + 1; row <= bottom; ++row) {
                matrix[row][right] = edge[k++];
            }
            if (top < bottom) {
                for (int col = right - 1; col >= left; --col) {
                    matrix[bottom][col] = edge[k++];
                }
            }
            if (left < right) {
                for (int row = bottom - 1; row > top; --row) {
                    matrix[row][left] = edge[k++];
                }
            }

            ++top;
            --bottom;
            ++left;
            --right;
        }
        return matrix;
    }
};
```

## 容易踩的坑

- 上边的循环遍历列，从 `left` 开始。左边的循环用 `row > top`，因为左上角已经由上边访问。
- 单行要跳过下边，单列要跳过左边。读和写的条件必须一致。比如 `3 × 5` 矩阵缩一圈后会剩一行，`5 × 3` 矩阵会剩一列。
- `while` 的两个条件都用 `<=`，让最后剩下的一行、一列或一个格子也能进入循环。每轮结束时更新四条边，避免反复处理同一圈。

设矩阵有 `R` 行、`C` 列。每圈最多有 `O(R + C)` 个格子，所有圈合起来恰好有 `R × C` 个格子，所以时间复杂度为 `O(R × C × log(R + C))`。排序缓冲区需要 `O(R + C)` 额外空间。函数按值返回矩阵，还会产生 `O(R × C)` 的返回副本。
