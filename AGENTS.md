# AGENTS.md

## 项目目标

维护一组开放、可组合的材料科学任务型 Agent skills。仓库当前以 Markdown 指引为主，面向不同 Agent 环境，不要求特定工具、服务或研究栈。

## 目录约定

- `skills/<skill-name>/SKILL.md`：每个 skill 的入口和核心任务流程。
- `references/`、`scripts/`、`assets/`：仅在某个 skill 有明确的复用需求时放入其目录。
- 根目录保持简洁；仓库规范写在本文件，skill 的领域流程写在对应 skill 中。

## Skill 内容要求

- 每个 skill 聚焦一个能被描述和验收的材料研究任务或任务阶段。
- 使用标准 YAML frontmatter，至少包含 `name` 和能说明适用场景的 `description`；`name` 与目录名一致。
- 指引应交代所需输入、关键步骤和可检查的完成条件，并把证据、假设和未解决信息分开。
- 工具、数据或计算结果只有在实际访问或运行后才能作为已验证结果陈述；无法访问时说明限制和所需输入。
- 把长篇、分支专用的内容放到配套参考文件，并在 skill 中说明何时读取。
- 使用当前状态描述规则与行为；不要把临时过程记录写成长期规范。

## 修改与检查

- 修改前检查目标 skill 的完整内容及其引用资源；只改与任务相关的文件。
- 新增或修改 skill 后，运行 `~/.codex/skills/.system/skill-creator/scripts/quick_validate.py <skill-directory>`。
- 针对具体任务做行为验证时，记录真实输入、输出和未验证部分；格式校验不代表科学结论正确。
- 未经用户明确指令，不创建 Git commit 或 push。

本仓库目前没有构建系统或测试套件。MCP 和知识库规范在实际需求形成后再制定。
