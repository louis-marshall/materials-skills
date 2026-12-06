# 数据契约 v0.1

## 实体与单位

- `structure`：晶格、元素、坐标、周期边界、占有率/无序情况；分子另记电荷、自旋与非周期边界。结构文件哈希仅用于精确身份，不等同物理去重。
- `configuration`：一个原子构型或轨迹帧，带父结构/轨迹 ID；同一材料可有许多帧。`material`：材料或晶相条目，不按化学式直接去重。
- `property_label`：明确计算条件下的结构/材料/构型的物性；允许标量、张量、曲线，必须注明单位、形状、坐标约定和标量化方法。总能与每原子能、晶格与总热导率、0 K 与有限温结果不可互换。
- `reference_method` 是参考计算方法而不是绝对真值。标签 `fidelity` 取 `dft`、`mlip`、`property_predictor`、`experiment` 或 `other`；MLIP 即使在 DFT 数据上训练也不是 DFT 标签。MLIP 辅助力常数与 DFT 混用须记录每一组件的来源。

## 记录示例（虚构，不是计算结果）

```yaml
schema_version: '0.1'
record_id: example-label-001
subject_kind: material # material | structure | configuration
structure_id: example-structure-001
structure_uri: structures/example.cif
structure_sha256: null # 正式记录填实际 hash
parent_structure_id: null
trajectory_id: null
chemical_system: [Mg, O]
composition: MgO
property: shear_modulus_vrh
value: 100.0
unit: GPa
conditions: {temperature_K: null, pressure_GPa: 0, regime: static_0K}
method: stress_strain
fidelity: mlip
provenance:
  source: internal_example
  source_version: null
  source_record_id: null
  source_url: null
  backend: ASE
  backend_version: null
  model: null
  model_sha256: null
  dft_protocol: null # functional, pseudopotential, ENCUT, k mesh, U, spin, SOC, etc.
  config_uri: null
  raw_output_uri: null
  license: null
quality:
  status: planned # planned | running | passed | failed | unsupported | review_required
  reason: illustrative_only
  uncertainty: null
  convergence_evidence: null
  reference_record_id: null
split: null # train | validation | test | external_test
```

## 正式交付门禁

1. `passed` 必须有原始输出、参数/模型版本、条件、单位、可追溯源 ID、可复现结构、质量判定证据；缺失不补猜。失败保留原因，不当作零值。例子不能进入真实数据。
2. 原始数据只读；规范化、转换、去重和拆分保留映射及处理日志。冻结版本、下载日期、许可、哈希与查询条件。材料与对应标签必须结构匹配；同式不同相分开。
3. 分组切分以任务对应的独立单位为准（轨迹/母晶体、结构原型、化学系统、分子骨架等），先切分再做增强、标准化拟合、校准和选择超参；避免训练/验证/测试及预训练重叠。预训练数据不可知时显式披露，限制泛化结论。
4. 数据集 manifest 至少列 `dataset_id/version/source/license/query/granularity/n_raw/n_valid/n_failed/n_unique/n_by_fidelity/n_by_split/coverage/manifest_sha256`。多物性记录真实交集，缺失标签显式 mask；报告去重公差与失败原因分布。
5. 每个计算 run 有 `run_id`、配置、代码提交/版本、输入/输出 manifest、随机种子、硬件/实际成本、失败与重试日志、参考协议。高成本任务有批准的资源上限。验收阈值由科研问题及试运行确定，禁止统一假设所有体系适用的固定阈值。
