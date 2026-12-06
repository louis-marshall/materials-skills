# Materials Skills

一个开放、可组合的材料科学 Agent skill 仓库。每个 skill 面向一类明确的研究任务，帮助 Agent 把科学问题转成可靠、可核查的工作过程与交付物。

本仓库以 MIT 的 [AtomisticSkills](https://github.com/learningmatter-mit/AtomisticSkills) 为重要对标项目，先从任务型指引开始，逐步积累材料领域的工作流。当前仓库只定义并收录 skills；MCP 工具和知识库的接口、内容规范会在具体需求出现后再单独设计。

## 当前内容

| Skill | 用途 |
| --- | --- |
| [`materials-task-framing`](skills/materials-task-framing/SKILL.md) | 将材料科研请求整理为明确的任务、约束、证据需求与验证计划。 |
| [`chemistry-systems`](skills/chemistry-systems/SKILL.md) | 定义材料体系、组成、晶相及搜索空间。 |
| [`materials-data`](skills/materials-data/SKILL.md) | 为材料科研任务选择和构建数据集，判断标签相容性、评测隔离与补数需求。 |
| [`dataset-registry`](skills/dataset-registry/SKILL.md) | 检索并审计数据来源、标签与覆盖范围。 |
| [`data-generation`](skills/data-generation/SKILL.md) | 规划数据生产、采样、主动学习和多保真标注。 |
| [`property-calculation`](skills/property-calculation/SKILL.md) | 选择物性计算方法并制定可复现协议。 |
| [`model-training`](skills/model-training/SKILL.md) | 设计材料模型训练、对照和评估计划。 |
| [`scientific-validation`](skills/scientific-validation/SKILL.md) | 审计材料模型、生成结构与科学结论的证据。 |

可按任务组合使用这些技能：定义体系 → 查询数据 → 补充数据或计算物性 → 训练 → 独立验证；单独任务不必执行完整流程。跨技能的数据字段和状态见 [数据契约](docs/data-contract.md)，[手工验收用例](docs/smoke-tests.md)列出了待执行的真实任务场景。

## 使用

将整个仓库克隆到本地，并将 `skills/` 加入 Agent 的技能搜索路径；保留仓库目录结构，以便技能引用共享数据契约。使用前检查 skill 的 `SKILL.md` 中的 `name` 和 `description`，并按任务需要调用。该仓库不依赖特定 Agent、MCP 服务、数据库或计算环境。文档和验收用例是任务指引，不代表计算或模型已实际运行。

## 新增 Skill

1. 在 `skills/` 下为单一、可识别的任务创建短小的 kebab-case 目录名。
2. 添加带有 YAML `name` 与 `description` 字段的 `SKILL.md`，明确触发场景、输入信息、工作步骤和完成条件。
3. 让指引区分已知证据、假设与待核实事项；需要真实工具或数据时，明确要求按实际可用能力执行并报告验证结果。
4. 仅当某个分支需要较长的专门说明时，才添加并从 `SKILL.md` 链接 `references/` 等资源。
5. 用本地 skill 校验器检查格式，并由使用者通过真实任务检验输出是否有用。

## 发展方向

先通过实际任务沉淀和修订 skills，再根据已验证的工作流讨论 MCP 工具与知识库的边界和规范。扩展应由稳定的任务需求驱动，不预设某个 Agent 框架或服务实现。

## 许可证

仓库初始发布的内容采用 [MIT License](LICENSE)，包括 `materials-task-framing`。从共享资料导入的六个 skills、其参考文件以及 `docs/data-contract.md`、`docs/smoke-tests.md` 未附来源许可证，其权利和再分发许可尚未核实；在完成核实前，不应视为已确认适用 MIT 许可。外部链接所指向的项目及数据仍受各自许可约束。
