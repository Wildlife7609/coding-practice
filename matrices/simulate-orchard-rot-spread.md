# Simulate Orchard Rot Spread · 果园腐烂扩散

给定一个由字符串组成的网格，`R` 表示腐烂的树，`T` 表示健康的树，`-` 表示空地。每天开始时已经腐烂的树会感染上下左右的健康树。返回指定天数后的网格。

## 多源 BFS

先把所有初始的 `R` 入队。每天开始时保存队列长度，这些树就是当天要处理的一层。遇到 `T` 时立刻标记为 `R` 并入队，避免同一棵树被多个邻居重复加入队列。当天只处理开始时保存的数量，所以新感染的树要等到下一天才扩散。

例如一行 `RTT`，第 1 天结束是 `RRT`，第 2 天结束才会变成 `RRR`。空地始终保持原样。

## 这次遇到的两个坑

- 固定当天的队列长度。如果用 `while (!q.empty())` 处理一天，刚加入的树也会在同一天扩散。
- 先复制队首坐标，再调用 `pop()`。用 `auto [x, y] = q.front()` 会复制坐标。若写成 `auto& [x, y]`，坐标会引用队首元素，`pop()` 后再读取它们会导致未定义行为。

## C++17 实现

```cpp
#include <queue>
#include <string>
#include <utility>
#include <vector>

using namespace std;

class Solution {
public:
    vector<string> simulateOrchard(vector<string>& orchard, int days) {
        int rows = orchard.size();
        int cols = orchard[0].size();
        queue<pair<int, int>> q;

        for (int row = 0; row < rows; ++row) {
            for (int col = 0; col < cols; ++col) {
                if (orchard[row][col] == 'R') {
                    q.push({row, col});
                }
            }
        }

        constexpr int offset[] = {0, 1, 0, -1, 0};
        while (days-- > 0 && !q.empty()) {
            int layerSize = q.size();
            while (layerSize-- > 0) {
                auto [row, col] = q.front();
                q.pop();

                for (int direction = 0; direction < 4; ++direction) {
                    int nextRow = row + offset[direction];
                    int nextCol = col + offset[direction + 1];
                    if (nextRow >= 0 && nextRow < rows &&
                        nextCol >= 0 && nextCol < cols &&
                        orchard[nextRow][nextCol] == 'T') {
                        orchard[nextRow][nextCol] = 'R';
                        q.push({nextRow, nextCol});
                    }
                }
            }
        }

        return orchard;
    }
};
```

网格初始扫描一次，每棵树最多入队一次，每次只检查四个方向。时间和最坏情况下的额外空间都是 `O(rows × cols)`。
