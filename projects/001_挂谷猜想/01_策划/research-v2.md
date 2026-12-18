# 挂谷集研究卡 v2

对应 content-v1.md，核查日 2026-12-15。沿用有界闭集即紧集版本，单位长度取一厘米。只讨论欧氏空间。

- 01–03、07、11。[Joshua Zahl，2025 年 12 月，综述首页定义、零面积构造归属及猜想 1.1](https://arxiv.org/pdf/2512.09397#page=1)。静态每向含单位线段，结论涉及闵可夫斯基与豪斯多夫维数。历史转针的连续运动条件及任意小面积解法见[剑桥期刊论文摘要](https://www.cambridge.org/core/journals/mathematical-proceedings-of-the-cambridge-philosophical-society/article/abs/some-remarks-on-the-kakeya-problem/F994CB74D52930B6A0209D8F52B66627)。另列原作者 [Besicovitch，1963，The Kakeya Problem](https://www.tandfonline.com/doi/abs/10.1080/00029890.1963.11992093) 供追溯，未通读付费全文。不可把静态零面积直接移给连续转针。
- 04–07。手算例子独立推导。初始三角形顶点 (0,1)，底边从 (−1,0) 到 (1,0)。剪开后左片向右平移 1，重合区顶点 (0,0)、(1,0)、(1/2,1/2)，面积 1/4。复制并旋转 90 度覆盖其余无向直线方向。这个模型只解释减面积，不能迭代宣称每次乘 3/4，不能用有限步推出零面积。
- 08–11。数格子演算。边长 1/m 的方格中若有 N 格碰到紧集，覆盖面积 N/m² 夹在集合面积与半径 √2/m 邻域面积之间，极限即集合面积。假设 m=10^k，N≈100^k/(10k)，则 N/m²→0，log N/log m→2，相邻计数之比趋于 100。这里是增长律示意，非实测序列或存在性证明。盒维数的直觉不够证明豪斯多夫维数下界。
- 12–13、15。[王虹与 Joshua Zahl，2025-02-24，论文摘要](https://arxiv.org/abs/2502.17655) 明确三维挂谷集两种维数均为三。球壳和圆周的反例由直线交点数直接推得。正体积不是满维的必然结果。例如取平面零面积挂谷集与单位闭区间的直积，所得体积为零。任意单位方向在水平面的投影长度至多为一，取相应平面线段的子段并同步改变高度即可容纳该空间方向的整段。
- 13–14。[OpenAI，2026-10-26，Local smoothing and the Kakeya conjecture](https://openai.com/index/building-scientific-understanding-with-academic-communities/) 报告模型给出所有维度局部光滑证明，从而推出挂谷与限制猜想，并公开自然语言稿和 Lean 证明。此处按公告归因，未独立重验或判断同行评审状态。波束和细管仅作类比，不能用示意图替代逻辑推导。几何离散化参见 Zahl 综述第 1 页猜想 1.2。

- 03。1917 年连续转针问题与面积任意小的结论见[陶哲轩的综述，第 1 页](https://www.ams.org/notices/200103/fea-tao.pdf#page=1)。
