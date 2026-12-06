---
name: data-generation
description: 材料数据生产。用于补物性标签、非平衡构型采样、主动学习、MLIP 蒸馏、多保真标注和高通量计算预算。
---

从实际缺口出发，最小化高成本参考计算；产出可追溯数据，不把 MLIP 结果称为 DFT。

1. 读取 `dataset-registry` 的 manifest 和缺口。按目的选择：已有结构补物性、生成新结构、采样 E/F/应力构型、教师蒸馏或主动学习。读取 [REFERENCE.md](REFERENCE.md) 对应分支。完成：定义样本单位、来源、目标分布、预算与停止条件。
2. 选择与体系/物性匹配的计算后端，由 `property-calculation` 制定计算协议。抽取独立参考集，覆盖元素、结构、目标值范围、离群区域；用成对 MLIP/DFT 或已有实验验证物性，不只看 E/F MAE。完成：预先定义可接受误差、失败率、OOD 路由，报告 pilot 实测成本。
3. pilot 成功后按预算扩大，使用稳定 ID、幂等任务、断点续跑、失败隔离，写出 [数据契约](../../docs/data-contract.md) 记录。需真实 DFT 的结构提交经批准的任务；存输入和原始输出、理论级别、收敛证据。完成：每个输入有结果状态和实际资源使用量。
4. 若研究多保真，构建同条件、同结构的 paired reference；用训练/校准部分学习偏差或分阶段微调，保留独立高保真测试。若主动学习，按不确定性与多样性选择新增 DFT 点并重新训练、重新评估。完成：来源分离、配对规则、预算曲线和冻结测试集可复现。
5. 汇总有效数据、独立结构、成本、失败原因、误差分布及未覆盖区域，交给 `model-training` 和 `scientific-validation`。若 pilot 不满足阈值，停止扩大，交付失败证据和替代方案。

交付：`generation_plan.yaml`、`run_manifest.json`、`labels`、`reference_pairs.csv`、`quality_report.md`。禁止未验证域的规模化伪标注、用模型自身验证其伪标签、静默丢弃失败项、重复同一轨迹污染测试集。
