## Introduction

JPEG（Joint Photographic Experts Group）是最经典的**有损图像压缩**标准，针对自然照片利用人眼的两类不敏感做压缩：对颜色细节不如亮度敏感、对高频（边缘、纹理的剧烈变化）不如低频敏感。其基线（baseline）编码管线如下：

1. Color Space Conversion（色彩空间转换）
2. Chrominance Downsampling（色度下采样）
3. Discrete Cosine Transform（离散余弦变换 DCT）
4. Quantization（量化）
5. Run-Length and [Huffman](/docs/CS/Algorithms/tree/Huffman-Tree.md) Encoding（游程编码 + 熵编码）

其中第 4 步量化是**唯一的有损环节**，其余都是可精确逆运算的变换（熵编码无损）。

## Pipeline

### 1. Color Space Conversion

把 RGB 转换为 **YCbCr**：Y 是亮度（luma），Cb / Cr 是两个色度（chroma，蓝色差、红色差）。转换矩阵是线性的、可逆的，本身不压缩数据，目的是把「明暗」与「颜色」分开，便于下一步区别对待。

```
Y  =  0.299 R + 0.587 G + 0.114 B
Cb = -0.1687 R - 0.3313 G + 0.5 B + 128
Cr =  0.5 R - 0.4187 G - 0.0813 B + 128
```

### 2. Chrominance Downsampling

人眼对色度的空间分辨率不敏感（色度细节主要来自视锥细胞，分辨率低于亮度），于是对 Cb、Cr 降采样。常见采样格式：

- **4:4:4**：不降采样，三个通道同分辨率；
- **4:2:2**：水平各减半，色度像素数为亮度的一半；
- **4:2:0**：水平和垂直各减半，色度像素数约为亮度的 1/4（常见默认）。

亮度 Y 保持全分辨率。这一步在观看影响很小的情况下大幅减少数据。

### 3. Block Splitting and DCT

图像被切成 8×8 的块，每块减去 128（把像素值平移到以 0 为中心），再做二维**离散余弦变换（DCT）**：

$$
F(u,v) = \frac{1}{4} C(u)C(v)\sum_{x=0}^{7}\sum_{y=0}^{7} f(x,y)\cos\frac{(2x+1)u\pi}{16}\cos\frac{(2y+1)v\pi}{16},
$$

其中 $C(0)=1/\sqrt{2}$，否则 $C(u)=1$。DCT 把 64 个空间域像素变换为 64 个频率系数：

- 左上角 `[0,0]` 是 **DC 系数**（块的平均亮度），其余是 **AC 系数**；
- 系数越往右下代表越高的空间频率，而自然图像的能量集中在低频（左上），高频系数本来就接近 0；
- DCT 本身可逆、不丢信息，只是把数据搬到一个「便于按重要性取舍」的坐标系；它与傅里叶变换有关，但只使用实数余弦基，且边界对称延拓减少了块边界不连续。

### 4. Quantization

用一张 8×8 的量化表逐系数做整数除法：

$$
\text{quantized}(u,v) = \operatorname{round}\!\left(\frac{F(u,v)}{Q(u,v)}\right).
$$

- 高频位置给大的量化步长，商被舍入成 0；低频步长小、保留较精。这一步把大量高频系数变成 0，是压缩率与画质的主要调节阀；
- 质量参数（quality factor，1~100）本质是在缩放量化表：quality 越高，量化步长越小、画质越好、文件越大；
- 因为做了舍入，**无法精确还原**，这就是有损的来源。量化表可针对不同用途自定义（如亮度与色度各一张）。

### 5. Run-Length and Entropy Coding

- 量化后的 8×8 系数按 **Zig-Zag（之字形）** 顺序扫描，使低频在前、高频在后，连续的 0 被集中到尾部；
- 对这些 0 做**游程编码（RLE）**：用「(连续 0 的个数, 下一个非零值)」表示，长串 0 被压成很少的符号；
- DC 系数在块间通常相近，先对相邻块 DC 差值编码（DPCM）；
- 最后对所有符号做**熵编码**：基线 JPEG 用 [Huffman 编码](/docs/CS/Algorithms/tree/Huffman-Tree.md)（高频符号用短码），也存在算术编码版本（JPEG 扩展 / 优化模式），压缩率略高但专利与复杂度因素使其不如 Huffman 普及。

解码是逆过程：Huffman / RLE 解码 → 反 Zig-Zag → 反量化 → 逆 DCT → 上采样 → YCbCr 转回 RGB。

## Variants and Modes

- **Baseline JPEG**：8-bit 样本、Huffman 编码、顺序编码，最广泛兼容。
- **Progressive JPEG**：分多次扫描逐步细化图像（先低频概貌，再高频细节），网页加载时有渐进显示效果，但解码内存与 CPU 略高。
- **JPEG 2000**：改用小波变换（wavelet）与 EBCOT 算术编码，支持更高压缩率、渐进传输、无损模式与感兴趣区域编码，但专利与复杂度导致普及度低于基线 JPEG。
- **M-JPEG**：逐帧独立 JPEG 的视频编码，不利用帧间冗余，压缩率低、码率波动大，适合监控 / 简单采集。
- **JPEG XL**：现代标准，融合预测、ANS 熵编码与 VarDCT，支持有损 / 无损、alpha、动画、高动态范围，压缩率优于 JPEG 且支持无损转码已有 JPEG。

## Trade-offs

- 适合**照片、连续色调**图像；不适合含锐利文字、线条、Logo 的图（8×8 块边界在高压下产生可见的 ringing / 块效应，文字边缘发虚），这类场景用 PNG（无损）或 WebP / SVG 更好。
- 压缩率与质量由量化表（quality）权衡；多次重新保存 JPEG 会反复量化，代际损失累积——编辑应保存为无损中间格式，最后再导出 JPEG。
- JPEG 只压缩**单帧静态图**；视频压缩（H.264/HEVC/AV1）在此基础上加入帧间预测、运动估计与变换，压缩率大幅提升。
- 色度下采样会丢失颜色细节，对需要精确颜色的医学、印刷、UI 截图场景应使用 4:4:4 或无损格式。
- 现代替代：WebP、AVIF（AV1 图像封装）、HEIC（HEVC）和 JPEG XL 在有损压缩率、alpha 通道、HDR 上均有改进，但兼容性与工具链成熟度各异。

## Links

- [Huffman Tree](/docs/CS/Algorithms/tree/Huffman-Tree.md)
- [Compress](/docs/CS/compress/Compress.md)
- [Algorithms](/docs/CS/Algorithms/Algorithms.md)

## References

1. [ITU T.81 / JPEG standard](https://www.w3.org/Graphics/JPEG/itu-t81.pdf)
2. Wallace, G. K. *The JPEG Still Picture Compression Standard*, CACM 1991.
3. Taubman, D. S. & Marcellin, M. W. *JPEG2000: Image Compression Fundamentals, Standards and Practice*.