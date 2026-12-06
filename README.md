# Materials Skills

一个开放、可组合的材料科学 Agent skill 仓库。每个 skill 面向一类明确的研究任务，帮助 Agent 把科学问题转成可靠、可核查的工作过程与交付物。

本仓库以 MIT 的 [AtomisticSkills](https://github.com/learningmatter-mit/AtomisticSkills) 为重要对标项目，先从任务型指引开始，逐步积累材料领域的工作流。当前仓库只定义并收录 skills；MCP 工具和知识库的接口、内容规范会在具体需求出现后再单独设计。

## 当前内容

| Skill | 用途 |
| --- | --- |
| [`materials-task-framing`](skills/materials-task-framing/SKILL.md) | 将材料科研请求整理为明确的任务、约束、证据需求与验证计划。 |

## 使用

把所需 skill 文件夹放入 Agent 支持的 skills 目录，或将该目录加入 Agent 的 skill 搜索路径。使用前检查 skill 的 `SKILL.md` 中的 `name` 和 `description`，并按任务需要调用。该仓库不依赖特定 Agent、MCP 服务、数据库或计算环境。

## 新增 Skill

1. 在 `skills/` 下为单一、可识别的任务创建短小的 kebab-case 目录名。
2. 添加带有 YAML `name` 与 `description` 字段的 `SKILL.md`，明确触发场景、输入信息、工作步骤和完成条件。
3. 让指引区分已知证据、假设与待核实事项；需要真实工具或数据时，明确要求按实际可用能力执行并报告验证结果。
4. 仅当某个分支需要较长的专门说明时，才添加并从 `SKILL.md` 链接 `references/` 等资源。
5. 用本地 skill 校验器检查格式，并由使用者通过真实任务检验输出是否有用。

## 发展方向

先通过实际任务沉淀和修订 skills，再根据已验证的工作流讨论 MCP 工具与知识库的边界和规范。扩展应由稳定的任务需求驱动，不预设某个 Agent 框架或服务实现。

## 许可证

本项目以 MIT License 发布，详见 [LICENSE](LICENSE)。
