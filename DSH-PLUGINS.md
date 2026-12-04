# DSH 配置清单（换机恢复用）

- 生成：2026-12-04 · DSH Desktop `0.2.2-rc.5` · Profile `desktop`
- 最近核对：2026-12-05 · 对照桌面 profile 配置、插件运行状态及 MCP 连接清单更新
- 配置目录：`C:\Users\11050\.dsh\profiles\desktop`

本清单记录三类内容：**插件**、**Skills**、**MCP**。

---

## 一、插件

### 插件列表（按加载顺序）

| # | 包名 | 版本 | 来源 |
|---|---|---|---|
| 1 | `@deepseek-ai/dsh-base` | 0.2.2-rc.5 | DSH 自带 |
| 2 | `@deepseek-ai/dsh-web-app` | 0.2.2-rc.5 | DSH 自带 |
| 3 | `dsh-payroll-audit` | 0.1.6 | 自己安装 · 工资表核对 |
| 4 | `dshmarket` | 1.86.0 | 自己安装 · 插件市场 |
| 5 | `dsh-context` | 0.90.1 | 自己安装 · 上下文看板 |
| 6 | `dsh-mobile-plugin` | 0.5.160 | 自己安装 · 手机端 API |
| 7 | `dsh-opencode-session` | 0.1.1 | 自己安装 · OpenCode Go 会话头 |
| 8 | `billion-context` | 0.1.218 | 自己安装 · 上下文压缩 |
| 9 | `@deepseek-ai/dsh-experimental-auto-review` | 0.2.2-rc.5 | DSH 自带实验包 · Auto 权限逐工具复核 |
| 10 | `dsh-manage-session` | 2.1.1 | 自己安装 · 会话管理台（归档/回收站） |
| 11 | `dsh-notify-me` | 1.28.8 | 自己安装 · 通知提醒 |
| 12 | `dsh-mcp-connector` | 0.2.125 | 自己安装 · MCP 连接器管理 |

第三方插件为第 3–8、10–12 项，其余是 DSH 自带。`@deepseek-ai/dsh-experimental-auto-review`
是随 DSH 发布的包；在此 profile 中已登记在 `bundles`，并由插件运行状态确认 active。

### 恢复步骤

1. 装同版本 DSH `0.2.2-rc.5`（首次启动会自动建好 `profiles\desktop`）。
2. 安装 9 个第三方插件：设置 → 插件 → 安装，依次装
   `dsh-payroll-audit@0.1.6`、`dshmarket@1.86.0`、`dsh-context@0.90.1`、
   `dsh-mobile-plugin@0.5.160`、`dsh-opencode-session@0.1.1`、`billion-context@0.1.218`、
   `dsh-manage-session@2.1.1`、`dsh-notify-me@1.28.8`、`dsh-mcp-connector@0.2.125`。
3. 用下面的内容覆盖 `profiles\desktop\package.json`：

```json
{
  "name": "dsh-profile-desktop",
  "private": true,
  "dependencies": {
    "billion-context": "0.1.218",
    "dsh-context": "0.90.1",
    "dsh-manage-session": "2.1.1",
    "dsh-mcp-connector": "0.2.125",
    "dsh-mobile-plugin": "0.5.160",
    "dsh-notify-me": "1.28.8",
    "dsh-opencode-session": "0.1.1",
    "dsh-payroll-audit": "^0.1.6",
    "dshmarket": "1.86.0"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app",
        "dsh-payroll-audit",
        "dshmarket",
        "dsh-context",
        "dsh-mobile-plugin",
        "dsh-opencode-session",
        "billion-context",
        "@deepseek-ai/dsh-experimental-auto-review",
        "dsh-manage-session",
        "dsh-notify-me",
        "dsh-mcp-connector"
      ]
    }
  }
}
```

4. 重启 DSH，去 设置 → 插件 核对 9 个第三方插件均为已启用，并确认对应运行项 `fiberPhase` 为 `active`；同时核对两个 DSH 自带 bundle 的状态。当前核对依据见本清单最近核对日期。

### OpenCode Go 请求头覆盖（必做）

如果 OpenCode Go 的 provider 路由键不是 `opencode`/`opencode-go`（cc-switch 生成的是
`cc-switch-open-code-go`），必须在 `cordis.patch.yml` 加一项覆盖，否则 `dsh-opencode-session`
不会注入请求头，请求会报 400 MissingSessionID：

```yaml
- id: opencode-go-session-header
  config:
    providers:
      - cc-switch-open-code-go
    mode: session-id
    debug: false
```

> cc-switch 会重写 `cordis.patch.yml` 里的 `llm-pi-ai` 段（模型列表）。重写后请确认文末
> 这条 `opencode-go-session-header` 仍在；若被覆盖掉，重新追加即可。

### billion-context 的隐式覆盖（务必知晓）

`billion-context` 只要出现在 `dsh.profile.bundles` 里，它自带的 `dsh.bundle.patch.yml`
就会自动叠加以下行为，**不需要、也不应该**手写进 profile 的 `cordis.patch.yml`：

- 关闭宿主 `compaction-basic` 的自动压缩（`auto: false`）
- **禁用 `/compact` 命令**（`command-compact: disabled: true`）——因为 bili 会在 wire 层拒绝该调用
- 给 4 个 agent preset（standard / ptc / minimal / cordis）注入 `biliBasicCompactionPolicy` 门控
- 给 `llm-deepseek`、`llm-deepseek-account` 的 `retryPolicy` 追加 `MALFORMED_RESPONSE` 重试码

换机后如果行为不一致（例如 `/compact` 又能用了、自动压缩抢跑），先检查 `billion-context`
是否在 bundles 中、`bili-compaction-gate` 行是否 active。

**注意**：不要 disable `bili-compaction-gate` 这一行，它是 preset 等待的服务；要卸载
billion-context，正确做法是把它从 `dsh.profile.bundles` 里移除。想恢复 `/compact`，在 profile 的
`cordis.patch.yml` 里对 `command-compact` 设 `disabled: false`（但调用仍会被 wire 层拒绝）。

### dsh-manage-session（会话管理台）

社区插件（`github.com/drscrewdriver/dsh-manage-session`，原名 `dsh-session-steward`），
补上 DSH 官方缺的「删除会话」：官方从 UI、Host 到持久层都没有删除能力，归档只是把 id 塞进
`archivedSessionIds`，日志文件永远留在磁盘上。

能力：

- **归档视图**：面板内「归档」域一屏列出所有已归档会话，按工作区分组计数
- **搜索**：工作区 chip + `工作区:` 前缀 + 标题/路径子串过滤
- **恢复**：等于取消归档，回到侧栏
- **删除**：先归档 → 搬进回收站 → 摘掉 uuid 记账，可随时还原（不做不可逆裸删）
- **回收站与周期压缩**：`trash` 搬到 `~/.dsh/trash/manage-session/<批次>/`，
  `compact` 按天/周/月合并成 `.tar.zst`，`restore` 原样搬回
- **收藏与批量操作**：星标、只看收藏、批量归档/批量删除（两步确认）
- **四门体检**：日志完整性 / 投影缓存 / 无损 JSON / 冷读收尾

配置命名空间 `manage-session`：

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关；关闭后管理台与所有 fenced 路由都不注册 |
| `historyFiles` | `true` | 归档 / 取消归档 / 删除（回收站）三条写路 |
| `healthCheck` | `true` | 四门体检与修复处方 |
| `directDelete` | `false` | 侧栏会话菜单是否出现「删除」行（默认关） |

入口位次：宿主提供侧栏顶部工具槽位时落在「插件」行之后，否则回落底栏。

命令行工具 `scripts/session-purge.mjs`（`trash` / `compact` / `restore`）在宿主运行时会拒绝
执行，需要 `--allow-running` 才跳过该保护；`compact` 之后要从 `.tar.zst` 还原，永久销毁批次要 `--yes`。

#### 当前运行状态

最近一次插件运行清单中只看到一条 `dsh-manage-session`：`include:dsh-manage-session`，状态为 `active`。
此前记录的市场热挂载与 `duplicate prefix route "/manage-session/api"` 冲突已不再出现在当前清单中；不要按旧记录重复卸载或调整配置。若会话管理功能再次报错，重新核对插件运行清单和 Host 日志，再更新本节。

---

## 二、Skills

> 最近核对：2026-12-05。此仓库没有项目内 `SKILL.md`；用户级目录 `C:\Users\11050\.agents\skills` 中 27 个可由锁文件确认来自 Matt Pocock 的 Skills，清单与用途见 [`skills.md`](skills.md)。

DSH 发行版还提供环境级 skills（例如 `dsh-doc`、Office 系列）；它们不是仓库 vendored 内容。迁移时需要分别确认目标 Harness 的内置 skill 可用性及用户级技能目录是否已安装。新增、删除或迁移技能后，按 AGENTS.md 规则更新 [`skills.md`](skills.md) 和本节，记录名称、来源、用途、安装位置与核实范围。

---

## 三、MCP

> 最近核对：2026-12-05。当前 Workspace `deepseek_harness_config` 有一个项目级 MCP 连接：Context7（serverName `context7`），Streamable HTTP，`https://mcp.context7.com/mcp`，始终注入。详细状态、工具、配额和核验限制见 [`mcp.md`](mcp.md)。

连接清单应以 Harness MCP 连接状态、Workspace 范围和工具目录实际状态为准；记录 serverName、传输方式、端点、scope、启用/注入状态、可用工具和核验日期。凭据及 header 值不得写入仓库；对连接存在但工具调用/健康检查异常的情况，要明确记作未完全核验，不可只写“已连接”。

---

## 四、凭据要重新录（不要拷 `.credentials.yaml`）

- DeepSeek 账号：设置 → 账号 → 重新登录
- OpenCode Go 的 Key：设置 → 模型 → OpenCode Go → 粘贴 `oc_sk_...`
