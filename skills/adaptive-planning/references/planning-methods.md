# 规划方法卡

| 方法 | 选择条件 | 失败/停止边界 |
|---|---|---|
| 依赖图 | 新机制需先确认数学、数值和实现前提 | 资格失败先修复，不启动下游昂贵实验 |
| 假设辨别/决策价值 | 不同解释预测不同结果，决策重要 | 若结果不会改变决策，通常不做；发表或风险控制价值另计 |
| Successive Halving/Hyperband | 多候选且较小训练预算能预测后续表现 | 低预算排序不可靠时不按其淘汰；保留对慢启动候选的检查 |
| Bayesian Optimization | 昂贵连续/混合空间、可定义目标及可行域 | 不能解释因果；评估噪声、约束、重复和独立确认 |
| Active Learning | 可廉价估不确定性/外推、昂贵标签可查询 | 不确定性未校准、选择分布偏差或覆盖不足须诊断 |
| Multi-Fidelity | 多精度计算共享目标且低/高保真存在可测关系 | 先校准偏差和排序；低保真不代表独立高精度物理验证 |
| Sequential Testing | 有预设统计停止方案及效应阈值 | 不在显著时任意停止；用固定样本、独立确认或有效序贯方法 |

理论决策价值：新数据后可采取最佳行动的预期效用，减去当前最佳行动效用与实验成本。若采用期望效用，概率、效用、成本单位需定义；评分不是严格的贝叶斯计算。相关不确定性和资源互斥意味着按价值/成本排序不保证全局最优。

成本维度：GPU/CPU 时、外部标签/DFT、存储、金钱、墙钟、人类审查；同维度记账，不直接相加。启动前检查预留，终止后释放。高价值但不够预算的候选提出授权请求，不能先跑再补票。

参考：[NIST DOE](https://itl.nist.gov/div898/handbook/pri/section3/pri33.htm)；Huan 等 [Optimal experimental design](https://www.cambridge.org/core/journals/acta-numerica/article/optimal-experimental-design-formulations-and-computations/38BBD0DC1A0386FDF306B6C0167DF7D9)；Li 等 [Hyperband](https://jmlr.org/papers/v18/16-558.html)；Howard 等 [Confidence sequences](https://doi.org/10.1214/20-AOS1991)。具体方法必须满足各自统计假设。
