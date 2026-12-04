# MCP 连接清单

## Context7

| 项目 | 当前状态 |
|---|---|
| 连接器 | Context7 (`context7-context7`) |
| Server 名称 | `context7` |
| 传输方式 | Streamable HTTP |
| 端点 | `https://mcp.context7.com/mcp` |
| 授权 | 当前连接记录为 `none`（无本地 API Key/Bearer 凭据配置） |
| 作用域 | 项目级；Workspace：`deepseek_harness_config` |
| 工具注入 | 始终注入 |
| 连接状态 | 总览状态显示连接记录存在、已启用且管理器 `ok`；但本轮单连接 `health_check` 再次返回“连接不存在、已停用或当前工作区不可见”，状态源相互矛盾 |
| 最近管理器检查 | 2026-12-05 00:51:44（Asia/Shanghai） |

### 可用工具

- `resolve-library-id`：按库/产品名称查找 Context7 兼容的 library ID；通常在查询文档前调用。
- `query-docs`：根据 library ID 和具体问题检索该库的最新文档与代码示例。

### 使用约定

1. 除非用户直接提供 `/owner/repo` 格式的 library ID，否则先调用 `resolve-library-id`。
2. 再调用 `query-docs`，问题聚焦在一个具体概念；项目明确使用某个版本时传入版本。
3. 不要把 API Key、Token 等凭据写进本文件或仓库；如日后启用需要凭据的认证方式，应存入 Harness 凭据管理。

### 来源与核验

- Context7 MCP 客户端说明：<https://context7.com/docs/resources/all-clients>
- Context7 安装说明：<https://context7.com/docs/installation>
- 本清单来自 Harness MCP 连接状态、脱敏配置导出、工具目录缓存及一次实际 `resolve-library-id` 调用。Workspace 过滤下的状态显示该项目有 Context7 连接，工具缓存中有 `resolve-library-id` 和 `query-docs` 两个工具；首次实际调用成功解析出官方 library ID `/upstash/context7`。
- 后续再次调用时 Context7 返回：`Monthly quota exceeded. Create a free API key at https://context7.com/dashboard for more requests.` 因此连接配置和工具注册存在，但当前账户月度免费配额已耗尽，文档查询调用暂不可用；恢复需要在 Context7 dashboard 建立 API Key，并用 Harness 凭据管理安全配置，而非写入此文档。
- 注意：尽管状态清单显示已连接，面向单连接的 `health_check` 和 `tools_list` 返回“连接不存在、已停用或当前工作区不可见”，与清单和工具缓存结果不一致。脱敏导出表明连接是手动配置、`authMode: none`，而且 `headers` 有一项被脱敏（名称为 `Accept`，值未写入本文件）。没有改动连接配置，也没有暴露或记录 header 值。
