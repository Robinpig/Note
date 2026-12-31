## Introduction

Miller–Rabin 素性测试是应用最广泛的**概率型素性判定**算法：给定奇数 $n$，随机选若干底数 $a$，通过模幂检验 $n$ 是否为素数。若 $n$ 为素数，测试一定通过；若 $n$ 为合数，单轮测试至少有 $3/4$ 的概率识破（返回「合数」），因此重复 $k$ 轮后误判概率不超过 $4^{-k}$。

它比试除法快得多（试除到 $\sqrt n$ 对 64 位整数不可行），也是 RSA 密钥生成、随机素数生成的基础组件。数论基础见 [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)，随机算法背景见 [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)。

## Fermat Test and Its Weakness

**费马小定理**：若 $p$ 为素数且 $\gcd(a,p)=1$，则

$$
a^{p-1} \equiv 1 \pmod p.
$$

由此可构造 Fermat 素性测试：给定 $n$，检查 $a^{n-1} \equiv 1 \pmod n$。但存在 **Carmichael 数**（如 $561 = 3\cdot 11\cdot 17$），对几乎所有与 $n$ 互质的 $a$ 都满足 $a^{n-1}\equiv 1$，却是合数；因此 Fermat 测试单独使用不可靠。Miller–Rabin 通过把 $n-1$ 分解为 $2^s d$ 并检查「非平凡平方根」排除了 Carmichael 数的漏判。

## Algorithm

设 $n$ 为大于 2 的奇数，写 $n-1 = 2^s d$，其中 $d$ 为奇数。对底数 $a$（$2 \le a \le n-2$）：

1. 计算 $x = a^d \bmod n$；
2. 若 $x = 1$ 或 $x = n-1$，则 $n$ 通过本轮测试（可能是素数）；
3. 重复 $s-1$ 次：$x = x^2 \bmod n$；若 $x = n-1$ 则通过本轮；若 $x = 1$ 则提前判定为合数（出现非平凡平方根 $1$）；
4. 若循环结束仍未遇到 $n-1$，则 $n$ 为合数。

原理：若 $n$ 为素数，则 $a^{n-1}=1$，且方程 $x^2 \equiv 1 \pmod p$ 只有解 $x \equiv \pm 1$，因此平方序列在到达 1 之前必然经过 $-1$。若 $n$ 为合数且上述过程不满足，称为「强伪素数」或「以 $a$ 为底通过测试」；可证明强伪证数量至多 $(n-1)/4$。

```java
boolean isProbablePrime(long n, int rounds) {
    if (n < 2) return false;
    for (long p : new long[]{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}) {
        if (n == p) return true;
        if (n % p == 0) return false;
    }
    long d = n - 1; int s = 0;
    while ((d & 1) == 0) { d >>= 1; s++; }
    for (int i = 0; i < rounds; i++) {
        long a = 2 + ThreadLocalRandom.current().nextLong(n - 3);
        long x = modPow(a, d, n);
        if (x == 1 || x == n - 1) continue;
        boolean composite = true;
        for (int r = 1; r < s; r++) {
            x = mulMod(x, x, n);
            if (x == n - 1) { composite = false; break; }
            if (x == 1) return false;
        }
        if (composite) return false;
    }
    return true;
}
```

- 当 $n < 2^{64}$ 时，使用已知的 7 个底数 `{2, 325, 9375, 28178, 450775, 9780504, 1795265022}` 可做到**确定性**判定（无随机性），覆盖全部 64 位整数；
- Java 的 `BigInteger.isProbablePrime(certainty)` 内部使用 Miller–Rabin（加上 Lucas 测试等增强），`certainty` 控制误判概率；
- 计算 $a^d \bmod n$ 用二进制快速幂，每次模乘在 64 位下需用 `__int128` 或 `BigInteger` 防溢出。

## Complexity

- 单轮：$O(\log n)$ 次模乘（快速幂）加上 $O(\log n)$ 次平方，每次模乘对大整数为 $O(\log^2 n)$ 位运算，总约 $O(\log^3 n)$ 位运算；对机器字长整数接近 $O(\log n)$。
- 重复 $k$ 轮：误判概率 $\le 4^{-k}$；工程中常用 20~40 轮或用 64 位确定性底数集，兼顾速度与可靠性。
- 生成 $b$ 位素数：随机选奇数，先试除小素数，再用 Miller–Rabin 检验；由素数定理，平均约 $\ln 2^b \approx 0.693b$ 个候选命中一个素数，期望测试次数 $O(b)$。

## Relation to Other Tests

- **Solovay–Strassen**：基于 Jacobi 符号，也是概率测试，误判概率同样至多 $1/2$；Miller–Rabin 通常更快更准。
- **AKS**：首个确定性多项式时间素性测试，但常数巨大，实际不用。
- **Baillie–PSW**：Miller–Rabin（底数 2）+ 强 Lucas 测试，在小范围内未发现反例，常用于高置信度快速筛选。
- **Pollard–Rho / 分解**：Miller–Rabin 只判定素性，不给出因子；合数需用 Pollard–Rho 等分解（见 [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)）。

## Links

- [Number_Theory](/docs/CS/Algorithms/Number_Theory.md)
- [Randomized](/docs/CS/Algorithms/paradigm/Randomized.md)
- [RSA](/docs/CS/Algorithms/crypto/RSA.md)
- [Bits](/docs/CS/Algorithms/paradigm/Bits.md)

## References

1. Miller, G. L. *Riemann's Hypothesis and Tests for Primality*, 1976.
2. Rabin, M. O. *Probabilistic Algorithm for Testing Primality*, 1980.
3. [Miller–Rabin 素性测试 - OI Wiki](https://oi-wiki.org/math/number-theory/prime/)
4. [Deterministic variants of the Miller–Rabin test (Wikipedia)](https://en.wikipedia.org/wiki/Miller%E2%80%93Rabin_primality_test)