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

两条连接均已连通、工具已注入当前会话（核验 2026-12-08 22:52）：

- `context7`（server `context7-context7`）— 检索库的最新文档与代码示例。streamable-http，`https://mcp.context7.com/mcp`，无鉴权；项目级，仅 `deepseek_harness_config` 可用；始终注入。工具：`resolve-library-id`、`query-docs`
- `notion`（server `notion-notion`）— Notion 页面与数据库的检索、读写。streamable-http，`https://mcp.notion.com/mcp`，OAuth 授权；全局范围；始终注入。共 73 个工具，常用 `notion-search`、`notion-fetch`、`notion-create-pages`、`notion-update-page`

健康检查：两个连接器均 1/1 Server 可用（ok）。实际调用已验证：Context7 检索有返回、配额未耗尽；Notion 检索与页面读取可用。

凭据不进本仓库：Context7 无鉴权，Notion 走 OAuth，换机后需重新授权。
