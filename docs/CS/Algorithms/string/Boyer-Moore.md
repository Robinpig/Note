## Introduction

Boyer–Moore（BM）算法从模式串的**末尾向前**比较，并在失配时利用两条启发式规则跳过尽可能多的文本字符：**坏字符规则（bad character rule）** 与 **好后缀规则（good suffix rule）**。它不需要逐字符扫描文本，平均性能优于 KMP，是 GNU grep、文本编辑器查找等工业实现的基础。

字符串匹配的总览见 [string-search](/docs/CS/Algorithms/string/string-search.md)。

## Bad Character Rule

设当前对齐位置为 $s$，从模式串末位 $j=m-1$ 向前比较。若在模式串位置 $j$ 与文本字符 $c=T[s+j]$ 失配：

- 在模式串中查找字符 $c$ 最右边的出现位置 $k$（要求 $k<j$）；
- 若存在，则把模式串右移 $j-k$ 位，使 $P[k]$ 对齐到 $T[s+j]$；
- 若不存在，则模式串可直接右移 $j+1$ 位，跳过整个已比较后缀。

预处理一个大小为 $|\Sigma|$ 的坏字符表 `last[c]`，记录 $c$ 在模式串中最右位置（不存在为 -1）。预处理 $O(m+|\Sigma|)$，每次失配的移动量由 $j-\text{last}[c]$ 给出。

坏字符规则实现简单，但对重复字符较多的模式（如 `baaa`）移动量可能很小；因此在工程实现中常配合好后缀规则使用。

## Good Suffix Rule

若失配发生在 $P[j]$，则 $P[j+1..m-1]$ 已经匹配文本中的一段（称为好后缀）。好后缀规则寻找：

- 模式串中是否还有另一段与好后缀相同的子串，且其左侧字符与 $P[j]$ 不同；
- 若不存在，则寻找好后缀的最长前缀，使其同时是模式串的后缀。

移动量由预处理出的 `goodSuffix[j]` 给出，预处理时间 $O(m)$（可用 Z 函数或前缀函数构造）。两条规则取**最大移动量**，既保证不漏解，又尽可能多地跳过文本。

## BMH and Variants

- **BMH（Boyer–Moore–Horspool）**：只保留坏字符规则，并以窗口**最后一个字符**查表决定移动距离。实现最简单、平均性能很好，是许多标准库的入门实现；最坏情况仍为 $O(nm)$。
- **Sunday 算法**：BMH 的变体，用窗口后一个字符查表，平均移动更大。
- **Galil 规则**：在好后缀规则基础上避免重复检查已经确认匹配的部分，可进一步降低比较次数。

经典 BM 的最坏时间复杂度为 $O(nm)$（预处理 $O(m+|\Sigma|)$），但平均情况是**亚线性**的：在许多输入上每个文本字符甚至不需要比较一次。对于需要严格 $O(n+m)$ 保证的场景，KMP 或 Z 函数更合适；需要高吞吐搜索时，BM 系列通常更快。

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [KMP](/docs/CS/Algorithms/string/KMP.md)
- [Rabin-Karp](/docs/CS/Algorithms/string/Rabin-Karp.md)
- [string](/docs/CS/Algorithms/string/string.md)

## References

1. Boyer, R. S. & Moore, J. S. *A Fast String Searching Algorithm*, CACM 1977.
2. Horspool, R. N. *Practical Fast Searching in Strings*, 1980.
3. [Boyer-Moore - Wikipedia](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string-search_algorithm)