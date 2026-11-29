# Cyclic Shift to a Reverse-Sorted Array（循环右移得到降序数组）

给定长度为 `n` 的非空整数数组 `nums`。一次右移 `t` 位会把末尾的 `t` 个元素按原顺序搬到开头，其中 `0 <= t < n`。返回能得到 `[n, n - 1, ..., 1]` 的 `t`。无解时返回 `-1`。

## 思路

结果的第一个数必须是 `n`。如果有解，原数组中的 `n` 只出现一次，所以找到 `n` 的位置 `start` 就确定了唯一候选切点。如果找不到 `n`，直接返回 `-1`。从 `start` 开始读满一圈，用 `(index + 1) % n` 回到开头，逐项验证 `n, n - 1, ..., 1`。重复值也会在验证时被发现。

例如 `[3, 2, 1, 5, 4]` 中，`5` 的下标是 `3`。从这里读一圈得到 `[5, 4, 3, 2, 1]`。搬到开头的后缀 `[5, 4]` 有 `5 - 3 = 2` 个元素，所以答案是 `2`。

## C++17

```cpp
#include <vector>

class Solution {
public:
    int solution(std::vector<int>& nums) {
        const int n = static_cast<int>(nums.size());
        int start = 0;
        while (start < n && nums[start] != n) {
            ++start;
        }
        if (start == n) return -1;

        int index = start;
        for (int expected = n; expected >= 1; --expected) {
            if (nums[index] != expected) return -1;
            index = (index + 1) % n;
        }

        return (n - start) % n;
    }
};
```

时间复杂度为 `O(n)`，额外空间复杂度为 `O(1)`。

## 容易踩的坑

- **固定数组长度。** `while (n--)` 用旧值判断是否进入循环，但在循环体开始前已经减了 `n`。例如长度为 `5`、当前下标为 `3` 时，下一下标本应是 `4`，却会算出 `4 % 4 == 0`。循环若走到原长度对应的最后一轮，还会对 `0` 取模。
- **逐项验证目标值。** `[3, 2, 0]` 严格递减，但第三项应该是 `1`，所以返回 `-1`。每次验证当前值也能避免把降序末尾的 `1` 和开头的 `n` 多比较一次。
- **返回右移次数。** `start` 是切点，`n - start` 是后缀长度。`start == 0` 时，`% n` 把结果从 `n` 变成 `0`。单元素 `[1]` 也返回 `0`。
