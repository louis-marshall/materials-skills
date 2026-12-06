# 科研上下文包与证据增量模板

## ContextPacket（逻辑模板，非实际库调用）

- packet_id / task_id / snapshot_revision / schema_version
- objective：本次问题、要改变的决策、验收条件
- authority：允许/禁止的读写、预算、停止条件
- definitions：术语、单位、固定版本、评价口径
- frozen_constraints：确认集、基线、指标、不可修改条件
- known_facts：陈述、evidence_id、审查状态、适用范围
- open_hypotheses：竞争解释、预测、关键未知
- prior_attempts：相关失败及其原因，禁止重复的配置
- dependencies：必要输入及状态
- evidence_access：URI、ID、hash/version、访问范围、如何按需读取
- omitted：省略信息及理由；unavailable：缺失和影响

## EvidenceDelta

- delta_id（幂等）/ task_id / base_revision
- evidence_added：原始来源、运行与分析 ID、效应/区间、方法、限制、支持或反对哪些假设
- artifacts：不可变引用、校验、访问范围
- failures_and_nulls：失败、无效、负结果、分母
- proposals：待审主张/新假设/决策及理由；不直接修改事实
- budget_actual：按维度记录；reproduce：复现入口和条件
- unresolved：冲突、缺口、依赖与请求

## 合并检查

1. 核验 schema、引用、作者权限、预算与 base revision。
2. 去重同一 delta；兼容增量可合并，过期快照先重核关键输入；冲突双向保留。
3. 事实/主张需独立审查并区分来源；科学分歧不通过最后写入者、投票或平均解决。
4. 提交后的共享修订可追溯。修订不得绕过确认冻结规则；纠正原结论以新证据与 supersedes/retraction 记录。

## 反例

- 两个执行者都引用同一批原始数据，不构成两次独立验证。
- 同一名称的能量指标一个为 eV/atom、一个为总 eV，不能直接合并。
- 新快照改变评价模型版本，旧任务输出不应自动归入新基准。
- 提炼时删去失败门禁，可能把接受样本的效果误当总体效果。
