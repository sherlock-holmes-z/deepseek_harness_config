# DSH 配置

## 插件

按 `dsh.profile.bundles` 的加载顺序，前两项随 DSH 自带：

- `@deepseek-ai/dsh-base` — 基础层（随 DSH 自带）
- `@deepseek-ai/dsh-web-app` — Web 应用层（随 DSH 自带）
- `dsh-payroll-audit` — 工资表核对（社保/公积金/个税）
- `dshmarket` — 插件市场，浏览/搜索/一键安装社区插件
- `dsh-context` — 上下文看板与 `/context` 命令
- `dsh-opencode-session` — 给 OpenCode Go 请求自动加会话头，修复 400
- `@deepseek-ai/dsh-experimental-auto-review` — Auto 权限逐工具 LLM 复核
- `dsh-manage-session` — 会话管理台（归档/删除/回收站/体检）
- `dsh-notify-me` — 离开页面时的通知提醒
- `dsh-mcp-connector` — MCP 连接器管理
- `dsh-better-sidebar` — 侧栏工作台：文件树与编辑器、Git 变更与提交图、任务/子代理视图、侧聊
- `dsh-mobile-plugin` — 手机端 API 与 relay 客户端

## Skills

来源 `mattpocock/skills`，共 27 个：

- `ask-matt` — 判断该用哪个工程技能/流程
- `code-review` — 检查代码规范和需求符合度
- `codebase-design` — 设计模块接口、找深化机会
- `diagnosing-bugs` — 诊断难复现的 bug 和性能退化
- `domain-modeling` — 梳理领域概念、术语表/ADR
- `grill-with-docs` — 结合项目文档访谈设计方案
- `implement` — 按规格/任务单实施代码
- `implement-spec` — 把规格/任务落实到代码
- `improve-codebase-architecture` — 扫描架构深化机会
- `pr` — 写 PR 描述
- `prototype` — 快速原型验证想法
- `research` — 研究问题并整理成 Markdown
- `retro` — 编码过程回顾
- `setup-matt-pocock-skills` — 一次性配置技能所需设施
- `tdd` — 测试驱动开发
- `to-spec` — 讨论整理成规格
- `to-tickets` — 拆成带依赖的任务单
- `triage` — 处理 issue/PR，分类并写任务说明
- `wayfinder` — 大工作规划成决策任务图
- `wizard` — 生成交互式 Bash 向导
- `grill-me` — 追问打磨计划
- `grilling` — 压力测试式访谈
- `handoff` — 整理会话交接文档
- `teach` — 向用户讲解新概念
- `to-questionnaire` — 整理成问卷
- `wait-what` — 换方式重新说明
- `writing-for-agents` — 编写供 Agent 使用的文档

## MCP

- `context7` — 检索库的最新文档和代码示例（工具 `resolve-library-id`、`query-docs`）
