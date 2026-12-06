# 模型与数据路由

| 模型 | 训练样本 | 学习任务 | 必要评价 |
|---|---|---|---|
| MLIP（SUS2/MTP/MACE 等） | 平衡及非平衡构型、E/F/应力 | 势能面及其导数 | 独立 MAE/RMSE、稳定运行、目标物性、域外表现 |
| 物性预测器 | 结构或组成 + 物性标签 | 直接估计性质 | MAE、rank、目标区命中、不确定性；同结构不泄漏 |
| DiffCSP | 组成和晶体结构 | 给定组成的结构预测 | 结构匹配、RMSD、有效率、稳定性；按版本核实约束 |
| MatterGen | 适当晶体结构；条件微调另需物性标签 | 无条件或受条件约束的生成 | 稳定/唯一/新颖、独立目标命中率、多样性与成本 |

## MatterGen 自定义物性微调（版本敏感）

依据 [官方 README](https://github.com/microsoft/mattergen) 的 `Fine-tune on your own property data`：核对训练数据预处理后，在 `PROPERTY_SOURCE_IDS` 注册自定义属性；给 train/val 的 CSV 增加对应标签列；使用 `csv-to-dataset` 重建缓存；增加 property embedding 配置（标量可参考既有配置，复杂属性须定制）；使用 `mattergen-finetune` 的 adapter 与 data module 配置；从产出的 checkpoint 条件生成。核实 test 不被微调使用。实际命令以当前仓库和 `--help` 为准。默认是否全量微调、冻结层、训练精度与硬件配置必须从实际版本核查。

热导率例：统一温度、晶格热导率定义和张量标量化方式；可考虑 log 变换（只对训练集拟合必要变换参数，处理正值域与异常），生成参数须使用同一编码约定。先低/中/高目标对照，每个目标使用相同生成预算，独立弛豫与热导率计算，比较分布及有效候选成本。对于多保真：DFT-only、MLIP-only、联合或阶段式；避免使用验证模型自己的标签判断命中。

在线物理引导与离线条件微调分开：前者改变采样算法，需要时间步、坐标系、梯度/力/应力、域外信任和数值稳定性验证；后者学习带标签结构分布。组合时独立消融二者的作用。

参考：[MatterGen 原始论文](https://www.nature.com/articles/s41586-025-08628-5)；[DiffCSP](https://github.com/jiaor17/DiffCSP)；[FAIR Chemistry](https://github.com/facebookresearch/fairchem)；[Matbench Discovery](https://github.com/janosh/matbench-discovery)。
