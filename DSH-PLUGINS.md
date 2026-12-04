# DSH 插件清单（换机恢复用）

- 生成：2026-12-04 · DSH Desktop `0.2.2-rc.5` · Profile `desktop`
- 配置目录：`C:\Users\11050\.dsh\profiles\desktop`

## 插件列表（按加载顺序）

| # | 包名 | 版本 | 来源 |
|---|---|---|---|
| 1 | `@deepseek-ai/dsh-base` | 0.2.2-rc.5 | DSH 自带 |
| 2 | `@deepseek-ai/dsh-web-app` | 0.2.2-rc.5 | DSH 自带 |
| 3 | `dshmarket` | 1.86.0 | 自己安装 · 插件市场 |
| 4 | `dsh-context` | 0.90.1 | 自己安装 · 上下文看板 |
| 5 | `dsh-mobile-plugin` | 0.5.160 | 自己安装 · 手机端 API |
| 6 | `dsh-opencode-session` | 0.1.1 | 自己安装 · OpenCode Go 会话头 |

第三方插件只有第 3–6 个，其余是自带的。

## 恢复步骤

1. 装同版本 DSH `0.2.2-rc.5`（首次启动会自动建好 `profiles\desktop`）。
2. 安装 4 个插件：设置 → 插件 → 安装，依次装
   `dshmarket@1.86.0`、`dsh-context@0.90.1`、`dsh-mobile-plugin@0.5.160`、`dsh-opencode-session@0.1.1`。
3. 用下面的内容覆盖 `profiles\desktop\package.json`：

```json
{
  "name": "dsh-profile-desktop",
  "private": true,
  "dependencies": {
    "dsh-context": "0.90.1",
    "dsh-mobile-plugin": "0.5.160",
    "dsh-opencode-session": "0.1.1",
    "dshmarket": "^1.86.0"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@deepseek-ai/dsh-web-app",
        "dshmarket",
        "dsh-context",
        "dsh-mobile-plugin",
        "dsh-opencode-session"
      ]
    }
  }
}
```

4. 重启 DSH，去 设置 → 插件 确认 4 个插件都是「已启用」。
5. 如果 OpenCode Go 的 provider 路由键不是 `opencode`/`opencode-go`（cc-switch 生成的是
   `cc-switch-open-code-go`），还要在 `cordis.patch.yml` 加一行覆盖，否则插件不会注入请求头：

```yaml
- id: opencode-go-session-header
  config:
    providers:
      - cc-switch-open-code-go
    mode: session-id
    debug: false
```

## 凭据要重新录（不要拷 `.credentials.yaml`）

- DeepSeek 账号：设置 → 账号 → 重新登录
- OpenCode Go 的 Key：设置 → 模型 → OpenCode Go → 粘贴 `oc_sk_...`
