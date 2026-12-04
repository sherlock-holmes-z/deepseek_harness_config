# Skills 清单

## 范围与迁移说明

- **项目内 Skills：未发现。** 检查当前仓库时没有找到 `SKILL.md` 或技能目录，因此下表是本机用户级目录 `C:\Users\11050\.agents\skills` 中来源可核实为 Matt Pocock 的 Skills，不代表仓库已经携带这些技能。
- **保留数量：27 个。** 本清单记录名称、用途和来源，便于迁移盘点；它不是技能本体。迁移时需要复制对应技能目录及其 `SKILL.md`、`references/`、`scripts/`、`assets/` 等资源，或从 `mattpocock/skills` 重新安装。仅复制本文件不会让目标 Harness/Codex 获得这些技能。
- 筛选依据本机 `C:\Users\11050\.agents\.skill-lock.json`：只保留记录来源为 `mattpocock/skills`（commit `abeeaf95660ba9e8b7c753eb38f441ca707a8823`）的 Skills；其他 Agent 专属技能及来源未核实的技能均已移除。
- 最近核对：2026-12-05；用户级目录与 `.skill-lock.json` 核对。本表 27 项的来源记录均为 `mattpocock/skills`，锁定 commit 如上。
- DSH 发行版随附的 Skills（例如 `dsh-doc`、Office 系列）不在上述用户级目录中，属于 Harness 环境提供的技能，不应误认为本项目已 vendored 的内容；迁移到其他运行环境时需另行确认其可用性。

## Matt Pocock Skills

| Skill | 作用 | 来源记录 |
|---|---|---|
| `ask-matt` | 根据需求判断适合使用哪个工程技能或工作流程。 | Matt Pocock |
| `code-review` | 对指定基准之后的变更分别检查代码规范和需求符合度。 | Matt Pocock |
| `codebase-design` | 设计模块接口、寻找模块深化机会、选择边界并提升可测试性与 AI 可导航性。 | Matt Pocock |
| `diagnosing-bugs` | 系统诊断难复现的 Bug 和性能退化。 | Matt Pocock |
| `domain-modeling` | 梳理项目领域概念；维护术语表或架构决策记录（ADR）。 | Matt Pocock |
| `grill-with-docs` | 结合项目文档深入访谈设计方案，并在适当时形成术语表和 ADR。 | Matt Pocock |
| `implement` | 根据规格或任务单实施代码变更。 | Matt Pocock |
| `implement-spec` | 将 `to-spec` / `to-tickets` 产出的规格与任务落实到代码中。 | Matt Pocock |
| `improve-codebase-architecture` | 扫描架构深化机会，生成可视化报告并深入讨论选定方案。 | Matt Pocock |
| `pr` | 编写 Pull Request 描述。 | Matt Pocock |
| `prototype` | 快速制作一次性原型，验证设计、状态模型或界面想法。 | Matt Pocock |
| `research` | 基于高可信一手来源研究问题，并将结果整理为仓库 Markdown 文档。 | Matt Pocock |
| `retro` | 对一次编码过程进行回顾总结。 | Matt Pocock |
| `setup-matt-pocock-skills` | 一次性配置工程技能使用所需的问题追踪、标签词汇和领域文档布局。 | Matt Pocock |
| `tdd` | 按测试驱动开发流程实现功能或修复问题。 | Matt Pocock |
| `to-spec` | 将讨论内容整理成规格并发布到已配置的问题追踪系统。 | Matt Pocock |
| `to-tickets` | 将计划或规格拆成带依赖关系的可执行任务单并发布。 | Matt Pocock |
| `triage` | 按角色和状态流转处理 issue 或外部 PR，分类并编写可供 Agent 执行的任务说明。 | Matt Pocock |
| `wayfinder` | 将超出单次会话容量的大型工作规划为共享决策任务图，并逐项推进。 | Matt Pocock |
| `wizard` | 为必须由人完成的基础设施、凭据或第三方控制台操作生成交互式 Bash 向导。 | Matt Pocock |
| `grill-me` | 通过持续追问打磨计划或设计。 | Matt Pocock |
| `grilling` | 对计划、决策或想法进行严格的压力测试式访谈。 | Matt Pocock |
| `handoff` | 将当前会话整理成便于另一 Agent 接手的交接文档。 | Matt Pocock |
| `teach` | 在当前工作区向用户讲解一个新技能或概念。 | Matt Pocock |
| `to-questionnaire` | 把无法由当前决策者完整回答的问题整理成问卷。 | Matt Pocock |
| `wait-what` | 当上一条解释未被理解时，停止并换一种方式重新说明。 | Matt Pocock |
| `writing-for-agents` | 编写供 Agent 使用的技能、指令文件及相关文档。 | Matt Pocock |

## 使用说明

这份清单只列出锁文件确认来自 Matt Pocock 的 Skills；其他来源或面向 Codex、Grok、Hermes、Kimi、DSH 的专属技能不属于本清单。迁移时可按表中的名称到 `mattpocock/skills` 获取对应技能目录，并检查是否包含额外参考文件或资源。
