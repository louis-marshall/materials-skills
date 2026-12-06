# 方法学来源与使用边界

- NIST/SEMATECH e-Handbook, [Choosing an experimental design](https://itl.nist.gov/div898/handbook/pri/section3/pri3.htm)：实验目标、随机化、区组、因子设计、响应面。
- NIST [Design selection](https://itl.nist.gov/div898/handbook/pri/section3/pri33.htm)、[Screening designs](https://itl.nist.gov/div898/handbook/pri/section3/pri3346.htm)、[Modeling DOE data](https://itl.nist.gov/div898/handbook/pri/section4/pri43.htm)：筛选和确认目标不同；部分因子设计必须检查 alias。
- Huan, Jagalur, Marzouk (2024), [Optimal experimental design: Formulations and computations](https://www.cambridge.org/core/journals/acta-numerica/article/optimal-experimental-design-formulations-and-computations/38BBD0DC1A0386FDF306B6C0167DF7D9)：理论框架与现代最优设计；本包只采用其决策思想，不声称实现严格贝叶斯最优。
- Howard et al. (2021), [Time-uniform, nonparametric, nonasymptotic confidence sequences](https://doi.org/10.1214/20-AOS1991)：序贯推断需满足具体统计假设；不替代普通固定样本检验的设计。
- Li et al., [Hyperband](https://jmlr.org/papers/v18/16-558.html)：计算资源自适应分配；前期指标不可靠时不能机械淘汰候选。
- W3C [PROV-DM](https://www.w3.org/TR/prov-dm/)：科研实体、活动、责任和派生溯源的设计参考；本包不声称完全实现 PROV 标准。

这些材料是方法库的阅读入口。领域专用物理判据、测量模型、数据适用域、实验预算与最小有效差异需要项目自行定义。任何启发式排序都必须经过真实回放验证。
