# 矩阵转置、旋转与翻转

设矩阵有 `n` 行、`m` 列，下标从 `0` 开始。下面的坐标都表示把旧格子 `(i, j)` 写到新矩阵的哪里。

| 操作 | 目标坐标 | 结果尺寸 |
| --- | --- | --- |
| 转置 | `(j, i)` | `m × n` |
| 左右翻转 | `(i, m - 1 - j)` | `n × m` |
| 上下翻转 | `(n - 1 - i, j)` | `n × m` |
| 顺时针旋转 90° | `(j, n - 1 - i)` | `m × n` |
| 逆时针旋转 90° | `(m - 1 - j, i)` | `m × n` |
| 旋转 180° | `(n - 1 - i, m - 1 - j)` | `n × m` |

用 `[[1, 2, 3], [4, 5, 6]]` 手算时，可以先跟踪左上角的 `1`。顺时针后它到右上角，逆时针后它到左下角。完整的顺时针结果是 `[[4, 1], [5, 2], [6, 3]]`。

## 方阵原地操作

转置时只遍历主对角线上方的格子，即 `j > i`。每对 `a[i][j]` 和 `a[j][i]` 只交换一次。

- 顺时针 90° = 转置，再左右翻转。
- 逆时针 90° = 转置，再上下翻转。
- 180° = 左右翻转，再上下翻转。这两步也适用于长方形矩阵。

```cpp
#include <algorithm>
#include <cstddef>
#include <vector>

using Matrix = std::vector<std::vector<int>>;

void transposeSquare(Matrix& a) {
    const int n = static_cast<int>(a.size());
    for (int i = 0; i < n; ++i) {
        for (int j = i + 1; j < n; ++j) {
            std::swap(a[i][j], a[j][i]);
        }
    }
}

void flipLeftRight(Matrix& a) {
    for (auto& row : a) {
        std::reverse(row.begin(), row.end());
    }
}

void flipTopBottom(Matrix& a) {
    std::reverse(a.begin(), a.end());
}

void rotateClockwiseSquare(Matrix& a) {
    transposeSquare(a);
    flipLeftRight(a);
}

void rotateCounterclockwiseSquare(Matrix& a) {
    transposeSquare(a);
    flipTopBottom(a);
}

void rotate180(Matrix& a) {
    flipLeftRight(a);
    flipTopBottom(a);
}
```

方阵转置和旋转耗时 `O(n²)`，额外空间为 `O(1)`。

## 长方形矩阵换行列

对 `vector<vector<int>>`，转置和旋转 90° 后，外层行数和每行的长度都要互换。通常开一个 `m × n` 的结果矩阵，按坐标逐格写入。下面是顺时针旋转的例子。

```cpp
Matrix rotateClockwise(const Matrix& a) {
    if (a.empty() || a[0].empty()) return {};

    const int n = static_cast<int>(a.size());
    const int m = static_cast<int>(a[0].size());
    Matrix result(m, std::vector<int>(n));

    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < m; ++j) {
            result[j][n - 1 - i] = a[i][j];
        }
    }
    return result;
}
```

转置时把写入位置改成 `result[j][i]`，逆时针旋转时改成 `result[m - 1 - j][i]`。时间和结果空间都是 `O(nm)`。

## 一维缓冲区里的长方形原地转置

如果数据存在一个按行排列的 `vector<int>` 里，转置只改变元素顺序和行列数，可以复用这块元素缓冲区。旧下标 `pos = i * m + j` 对应的新下标是 `j * n + i`。以 `2 × 3` 为例，下标 `1 → 2 → 4 → 3 → 1` 形成一个环。

和数排列的环长一样，用 `visited` 记录走过的位置。搬值时用一个临时变量保存手上的元素，每次将它放进下一格，同时取出那格被替换的旧值。整张表处理完再交换行列数，计算下标时始终用原来的尺寸。[排列环题解](../arrays/permutation-operations.md)

```cpp
void transposeFlat(std::vector<int>& data, std::size_t& rows, std::size_t& cols) {
    std::vector<bool> visited(data.size(), false);
    for (std::size_t start = 0; start < data.size(); ++start) {
        if (visited[start]) continue;

        std::size_t pos = start;
        int value = data[pos];
        do {
            const std::size_t next = (pos % cols) * rows + pos / cols;
            std::swap(value, data[next]);
            visited[pos] = true;
            pos = next;
        } while (pos != start);
    }
    std::swap(rows, cols);
}
```

这里假设 `data.size() == rows * cols`，行列数是两个独立变量。耗时 `O(nm)`，使用 `O(nm)` 个额外标记位。复用元素缓冲区仍需要这张访问表，如果题目要求严格的 `O(1)` 额外空间，这个版本就不满足。
