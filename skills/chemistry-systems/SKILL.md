---
name: chemistry-systems
description: 化学体系与材料搜索空间。用于限定元素/化学式、区分晶相与空间群、设计掺杂缺陷或选择逆向设计候选体系。
---

把科研意图转为可计算的搜索空间。产出 `system_spec.yaml`，而不是只给材料名称。

1. 明确目标物性、相态/维度、温压/环境、允许元素、组成约束和是否允许缺陷。未知写 `null`；若缺失会改变科研目标，列为决策点。完成：目标和硬约束能被程序判定。
2. 选择搜索模式：固定组成 → CSP；可变组成 → 化学体系条件生成；已知主体 → 局部结构编辑；已知目标物性 → 条件生成或外部引导。查阅 [REFERENCE.md](REFERENCE.md) 中对应体系分支。完成：说明可变变量、冻结变量、适用模型及实际支持接口。
3. 对已有结构核验周期性、化学计量、晶胞原子数、对称性公差、原子重叠、占有率。保留原始结构及归一化映射；按结构匹配而非 CIF 的 P1 字符串判断晶相。完成：每个候选有可解析结构和状态，异常隔离。
4. 选取至少一个已知参考晶相（若存在）、合理竞争相与搜索范围；调用 `dataset-registry` 确认参考来源。完成：参考结构 ID、稳定条件和选择理由可追溯。

交付：`system_spec.yaml`（allowed_elements、composition_constraints、pbc、atom_count_range、phase_or_prototype、defect_constraints、conditions、target_properties、search_mode、reference_ids、unknowns）；候选清单；对应 [共享数据契约](../../docs/data-contract.md)。

门禁：元素覆盖不等于势函数适用；新坐标不等于新晶相；在固定压力下的相稳定性不能直接推广至其他压力。涉及化学可行性、电荷态、磁性或无序时按体系验证，不强行用理想中性晶胞替代。
