# NOTICE — 本目录图片的出处与版权

本目录中的两张图为**论文原图**，与本篇笔记自绘的示意图（位于上一级 `images/`）分开存放，以便清晰标示来源与权利归属。

## 1. 论文原图（2 张）

| 文件名 | 对应原图 | 说明 |
| --- | --- | --- |
| `fig1-transformer-architecture.png` | Figure 1 | Transformer 整体架构：编码器/解码器各 6 层，含多头注意力、前馈网络、残差与 LayerNorm、位置编码 |
| `fig2-attention-mechanisms.png` | Figure 2 | 左：缩放点积注意力；右：多头注意力（多个注意力层并行） |

**来源论文**

> Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., and Polosukhin, I. *Attention is all you need.*
> **NeurIPS 2017**（第 31 届神经信息处理系统大会）。arXiv: [1706.03762](https://arxiv.org/abs/1706.03762)

**版权归属**：上述图片版权归**原作者**所有（NeurIPS 2017 论文集 / arXiv 预印本）。此处引用**仅限个人学习、评论与说明之用**，并在笔记正文中标注了原图编号；**不得用于再分发、商用或改编**。如需他用请自行联系权利人取得授权。

## 2. 关于本仓库的原创图

本篇笔记另有 4 张**自绘示意图**，位于上一级 `images/`：

| 文件名 | 内容 |
| --- | --- |
| `figA-rnn-vs-transformer.png` | RNN 的串行依赖 vs Transformer 的全连接注意力（说明"旧模型卡在哪"） |
| `figB-qkv-pipeline.png` | Q、K、V 的生成与"相似度 → softmax → 加权求和"流水线 |
| `figC-positional-encoding.png` | 不同维度的正弦波、位置编码矩阵的斜条纹、每个位置的唯一"指纹" |
| `figD-fourier-analogy.png` | 傅里叶分解 vs 位置编码的"反向合成"（三个转速不同的钟） |

这些图由本笔记整理者使用 matplotlib 绘制，可自由转载（注明来源即可）。
