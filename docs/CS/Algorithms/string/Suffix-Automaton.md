## Introduction

后缀自动机（Suffix Automaton，SAM）是一个接受字符串 $S$ 所有后缀的**最小确定性有限自动机**（DFA），也是状态数最少的「子串语言」自动机：它识别 $S$ 的所有子串，状态数不超过 $2|S|-1$，转移数不超过 $3|S|-4$，因此可以在 $O(|S|)$ 时间和空间中构造。

SAM 与 [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)、[Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md) 解决同一类问题，但 API 不同：SAM 从初始状态出发，沿任意路径读出 $S$ 的一个子串；每个状态对应一组 **endpos 相同**的子串。它常用于子串出现次数、最长公共子串、字典序第 $k$ 小子串、不同子串个数等，代码比后缀树短得多。总览见 [string-search](/docs/CS/Algorithms/string/string-search.md)。

## Endpos Equivalence

对 $S$ 的每个非空子串 $t$，定义 $\operatorname{endpos}(t)$ 为 $t$ 在 $S$ 中所有结束位置的集合。两个子串若 endpos 相同，则它们属于同一个**等价类**；SAM 的每个状态恰好对应一个等价类。

关键性质：

- 同一等价类中的子串长度构成连续区间 $[minlen, maxlen]$，其中 $maxlen$ 是该状态代表的**最长**子串长度，$minlen = maxlen(\text{link}(st)) + 1$；
- 每个状态的所有子串在原串中的出现次数相同（都等于该状态的 `occ`，即 endpos 大小）；
- 沿着 SAM 的转移边走，等价于在当前子串后追加字符；从初始状态到任意状态的路径对应一个子串。

## Structure and Construction

每个状态包含：

- `next[c]`：字符 $c$ 的转移；
- `link`：后缀链接，指向「当前状态所有子串的最长真后缀」所在状态；
- `len`：该状态能表示的最长子串长度；
- `occ`（可选）：该状态子串出现次数。

初始状态 `root` 的 `len = 0`、`link = -1`。增量构造按字符从左到右进行，设当前整个串对应状态 `last`：

```text
extend(c):
    cur = new state; cur.len = last.len + 1
    p = last
    while p != -1 and p.next[c] is empty:
        p.next[c] = cur
        p = p.link
    if p == -1:
        cur.link = root
    else:
        q = p.next[c]
        if p.len + 1 == q.len:
            cur.link = q
        else:
            clone = copy of q with len = p.len + 1
            while p != -1 and p.next[c] == q:
                p.next[c] = clone
                p = p.link
            q.link = cur.link = clone
    last = cur
```

- **为什么总状态数线性**：每次扩展至多新建 `cur` 与 `clone` 各一个；`clone` 的引入保证 `len(link(v)) < len(v)` 且所有转移指向等价类。
- **为什么总转移数线性**：SAM 的转移数与状态数同阶（常数上界 $3n-4$）。

## Common Operations

### Occurrence Count

构造时每个 `cur` 标记 `occ = 1`（`clone` 为 0），然后按 `len` 从大到小在**后缀链接树**上累加：

$$
occ[link(v)] \mathrel{+}= occ[v].
$$

则 `occ[v]` 就是状态 $v$ 所代表子串在原串中的出现次数；查询模式 $P$ 出现次数时，沿转移读完 $P$，若成功到达状态 $v$，答案即 `occ[v]`。

### Longest Common Substring

求 $S$ 与 $T$ 的最长公共子串：对 $S$ 建 SAM，然后从 `root` 开始扫描 $T$：

- 若当前状态有字符 $c$ 的转移，前进并 `len++`；
- 否则沿 `link` 回退，直到有转移或回到根；回退后把当前匹配长度设为 `st.len`，再走转移；
- 记录过程中的最大匹配长度。

时间 $O(|S|+|T|)$。

### Distinct Substrings and k-th Substring

- **不同子串个数**：每个状态 $v$ 表示的长度区间有 $len[v] - len[link[v]]$ 个不同子串，总和即答案。
- **字典序第 $k$ 小子串**：先在 DAG 上逆拓扑序求每个状态出发的路径数（即不同子串数），再按字符从小到大贪心走转移，根据各分支路径数决定是否跳过；也可把每个状态表示的区间分别计数。需处理空串 / 重复子串的计数约定。
- **子串字典序排名 / 多串公共子串**：可用广义 SAM（把多个串插入，重置 `last = root`）或后缀数组 + LCP 统一处理。

## Comparison with Suffix Array and Suffix Tree

| 结构 | 空间 | 构造 | 强项 | 弱项 |
| :-- | :-- | :-- | :-- | :-- |
| 后缀自动机（SAM） | $O(n)$ | 在线 $O(n)$ | 子串出现次数、LCS、字典序子串、多串统计 | 每个状态需存转移（字符集大时用 map），实现细节多 |
| 后缀数组 + LCP | $O(n)$ | $O(n\log n)$ / $O(n)$ | 定位后缀、区间二分、静态查询、实现较直观 | 子串枚举需借助 LCP 与 LCP 区间 |
| 后缀树 | $O(n)$ | $O(n)$ 但实现复杂 | 后缀共享、线性查询 | 常数大、内存多、构造难 |

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [string](/docs/CS/Algorithms/string/string.md)
- [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)
- [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)
- [Aho-Corasick](/docs/CS/Algorithms/string/Aho-Corasick.md)

## References

1. Blumer, A. et al. *The Smallest Automaton Recognizing the Suffixes of a String*, 1984.
2. [后缀自动机 - OI Wiki](https://oi-wiki.org/string/sam/)
3. [Suffix Automaton - CP-Algorithms](https://cp-algorithms.com/string/suffix-automaton.html)
4. Crochemore, M. & Rytter, W. *Jewels of Stringology*.