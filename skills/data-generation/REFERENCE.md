# 数据生产分支

| 目的 | 输入 | 方法 | 输出 |
|---|---|---|---|
| 补物性 | 已有结构、缺失标签 | 适用 MLIP + 弹性/声子/MD 等 | 每种材料的物性记录 |
| 新结构 | 成分/原型/生成候选 | 替换、CSP、扩散、弛豫、去重 | 新结构候选；独立 DFT 确认后才升级证据 |
| E/F/应力 | 平衡结构 | 扰动、应变、MD、反应路径、缺陷；真实 DFT 标注 | 原子构型帧 |
| 蒸馏 | 教师势函数、代表性构型 | 教师评估 E/F/应力 | MLIP 伪标签及教师版本；独立 DFT 检验学生 |
| 主动学习 | 初始训练集和 MLIP | 采样→不确定性+多样性→DFT→训练→独立验证 | 逐轮真实 DFT 增量及成本曲线 |

多保真度：先测试少量真实参考；比较高保真单独、低保真单独、联合或分阶段模型；同等高保真/总成本预算，分别报告。低保真→高保真可用差值学习或连续微调，但要验证不同材料族的偏差和标签噪声；不能未经检验地拼接不同 DFT 泛函或实验条件。用于跨组成的能量时必须处理一致参考能与相图兼容性。

成本估算：实际试跑抽样，记录 `N_valid/N_attempted`、CPU/GPU 小时、每材料分位耗时、失败重试和 DFT 等待。总成本按各阶段实测分布和规模外推；明确并行效率、存储和最终验证开销。生产前设置 `max_gpu_hours`、`max_dft_jobs`、停止失败率和最大重试数（由项目预算决定）。

参考： [DP-GEN](https://github.com/deepmodeling/dpgen)（主动学习）；[Phono3py + pypolymlp](https://phonopy.github.io/phono3py/pypolymlp.html)（少量参考计算训练势函数、扩充位移力）；[AtomisticSkills](https://github.com/learningmatter-mit/AtomisticSkills)（计算工具组合）；[FAIR Chemistry datasets](https://facebookresearch.github.io/fairchem/introduction/)（构型数据与域）。
