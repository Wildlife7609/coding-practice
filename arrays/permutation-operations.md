# Permutation Operations（排列复原的最少次数）

给定 `1` 到 `n` 的排列 `p`。每轮用当前数组生成新数组，题目的 1-based 规则是 `next[i] = cur[p[i]]`。求至少做一轮后，数组第一次恢复原样需要几轮，返回答案对 `10^9 + 7` 取模的结果。初始数组的元素互不相同，可以用位置编号代表它们。

## 思路

**把重排规则看成下标之间的跳转。** `p[i]` 表示新第 `i` 格从上一轮的第 `p[i]` 格取值。以 `p = [2, 1, 4, 5, 3]` 为例，追踪第 1 格的来源得到 `1 → 2 → 1`，所以它每两轮恢复一次。第 3 格的来源是 `3 → 4 → 5 → 3`，周期是三轮。最少等 `lcm(2, 3) = 6` 轮，两组才同时恢复。

`visited[pos]` 记录这一格是否走过。每走到一格就标记、计数，然后跳到下一格。C++ 下标从 `0` 开始，所以跳转写成 `pos = p[pos] - 1`。每个位置只属于一个环，外层循环遇到标记过的位置就跳过。

**用质因数的最高指数求最小公倍数。** 比如环长为 `4` 和 `6`，需要两个 `2` 才能被 `4` 整除，再加一个 `3` 就也能被 `6` 整除。于是 `maxExponent[2] = 2`，`maxExponent[3] = 1`，答案是 `2 × 2 × 3 = 12`。记录完指数后，每乘一次就可以取模。

## C++17

```cpp
#include <algorithm>
#include <vector>

class Solution {
public:
    int countOperations(std::vector<int>& p) {
        const int n = static_cast<int>(p.size());
        std::vector<bool> visited(n, false);
        std::vector<int> lengths;

        for (int start = 0; start < n; ++start) {
            if (visited[start]) continue;

            int pos = start;
            int length = 0;
            while (!visited[pos]) {
                visited[pos] = true;
                ++length;
                pos = p[pos] - 1;
            }
            lengths.push_back(length);
        }

        std::vector<int> maxExponent(n + 1, 0);
        for (int length : lengths) {
            for (int factor = 2; factor * factor <= length; ++factor) {
                int exponent = 0;
                while (length % factor == 0) {
                    length /= factor;
                    ++exponent;
                }
                maxExponent[factor] = std::max(maxExponent[factor], exponent);
            }
            if (length > 1) {
                maxExponent[length] = std::max(maxExponent[length], 1);
            }
        }

        constexpr int MOD = 1'000'000'007;
        long long answer = 1;
        for (int factor = 2; factor <= n; ++factor) {
            for (int count = 0; count < maxExponent[factor]; ++count) {
                answer = answer * factor % MOD;
            }
        }
        return static_cast<int>(answer);
    }
};
```

总时间复杂度是 `O(n))，额外空间复杂度是 `O(n)`。每个长度为 `k` 的环最多试除到 `sqrt(k)`，所有环长加起来是 `n`，因此试除的总工作量也在 `O(n)` 内。

## 容易踩的坑

- **至少操作一次。** 对于 `p = [1, 2, ..., n]`，每个环长都是 `1`，答案自然是 `1`。
- **补记剩下的质因数。** 环长为 `2` 或 `3` 时，试除循环一次都进不去。用循环后的 `if (length > 1)` 记录剩下的质因数。因子最大可能等于 `n`，所以表要开 `n + 1` 格。
- **取模的时机。** 逐个用 `a / gcd(a, b) * b` 合并最小公倍数时，真实结果可能超出 `long long`。如果中途先取模，下一步的 `gcd` 可能变了。保留最高指数后，最后的乘法可以逐步取模。
- **整轮模拟的成本。** 每轮重排要扫整个数组。长度分别为 `49,999` 和 `50,000` 的两个环要将近 25 亿轮才能同时复原。

[题目来源 · FastPrep](https://www.fastprep.io/problems/wolverine-trading-count-operations)
