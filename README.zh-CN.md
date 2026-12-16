<p align="center">
  <img src="packages/website/public/logo.svg" width="64" height="64" alt="上游 Paseo 图标">
</p>

<h1 align="center">StarAI Mobile</h1>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">StarAI 手机 AI 工作站的二次开发基础。</p>

---

> [!WARNING]
> **当前仅为二开基础代码。** 本仓库基于 [Paseo v0.21.5](https://github.com/getpaseo/paseo/tree/v0.21.5)，采用 Apache-2.0 协议，并调整了 StarAI 项目元数据和介绍文档。StarAI 账号登录、模型中转站、余额扣费、个人独立云工作区、资源计量和生产部署 **尚未接入**。不要将目前的上游开发版本当作已完成的 StarAI 多用户云服务开放给公众。

StarAI Mobile 是 StarAI 独立手机 AI 工作站的开发起点。上游基础包含 Expo / React Native 手机与 Web 客户端、Agent 服务、命令行、加密中继和桌面端，可在开发机或自托管服务器运行。这些是继承自 Paseo 的基础能力；StarAI 的生产账号体系、隔离云工作区和计费流程仍需开发。

### 已继承的上游能力

- 原生 iOS 和 Android App，以及 Web、桌面端与 CLI。
- Agent 会话、工作区文件、终端、Git 差异审查与并行 worktree。
- 支持通过本机安装的多种上游 Agent CLI，包括 Pi。
- 自托管 daemon 和可选的端到端加密设备中继。
- 可扩展客户端界面、daemon 操作、Provider 与工作流的插件机制。

本代码以独立上游项目 Paseo 为基础，保留了上游完整提交历史、Apache-2.0 许可证、原作者署名和第三方许可证声明。请参阅 [上游 v0.21.5 发布版](https://github.com/getpaseo/paseo/releases/tag/v0.21.5)、[原始代码仓库](https://github.com/getpaseo/paseo)以及下方链接的 Paseo 产品与开发文档。

### StarAI 接入进度

计划面向所有 StarAI 注册用户开放，所有人使用相同的功能、资源规则与费率，不设会员档位；工作站费用计划从用户的 StarAI 余额扣除。以上产品规则目前尚未在代码中实现。

## 插件

继承自 Paseo 的插件机制可扩展 daemon 和客户端（包括手机端）。只安装可信来源的插件。

**[Paseo 上游插件目录](https://paseo.sh/plugins)** · **[Paseo 上游插件开发文档](https://paseo.sh/docs/plugins)**

以上链接指向 Paseo 上游的扩展生态；StarAI 专属插件服务尚未配置。

## 快速开始

Paseo 会运行一个名为 daemon 的本地服务，用来管理你的 coding agents。桌面 app、移动 app、Web app 和 CLI 等客户端都会连接到它。

### 前置条件

你至少需要安装一个 agent CLI，并用你的凭据完成配置：

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Codex](https://github.com/openai/codex)
- [GitHub Copilot](https://github.com/features/copilot/cli/)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://pi.dev)

### 桌面 app（推荐）

从 [paseo.sh/download](https://paseo.sh/zh-CN/download) 或 [GitHub releases 页面](https://github.com/getpaseo/paseo/releases)下载。打开 app 后 daemon 会自动启动，不需要再安装其他东西。

如果要从手机连接，在 Settings 中扫描显示的二维码。

### CLI / 无头模式

安装 CLI 并启动 Paseo：

```bash
npm install -g @getpaseo/cli
paseo
```

Paseo 启动后会询问是否启用端到端加密中继以进行设备配对。如果拒绝，可以通过 TCP、Tailscale 或其他 VPN 直接连接。这个方式适合服务器和远程机器。

完整安装和配置见：

- [文档](https://paseo.sh/zh-CN/docs)
- [配置参考](https://paseo.sh/zh-CN/docs/configuration)

## CLI

你能在 app 中完成的事情，也都可以在终端中完成。

```bash
paseo run --provider claude/opus-4.6 "implement user authentication"
paseo run --provider codex/gpt-5.4 --worktree feature-x "implement feature X"

paseo ls                           # 列出正在运行的 agents
paseo attach abc123                # 实时流式查看输出
paseo send abc123 "also add tests" # 发送后续任务

# 在远程 daemon 上运行
paseo --host workstation.local:6767 run "run the full test suite"
```

更多内容见[完整 CLI 参考](https://paseo.sh/zh-CN/docs/cli)。

## Skills

Skills 会教你的 agent 使用 Paseo 来编排其他 agents。

```bash
npx skills add getpaseo/paseo
```

然后在任意 agent 对话中使用：

- `/paseo-handoff` — 在 agents 之间交接工作。我会用它先和 Claude 规划，再交给 Codex 实现。
- `/paseo-advisor` — 启动单个 agent 作为 advisor，提供第二意见，但不把工作委托出去。
- `/paseo-committee` — 组建两个风格互补的 agents，让它们后退一步做根因分析并产出计划。

## 开发

Monorepo 包结构速览：

- `packages/server`：Paseo daemon（agent 进程编排、WebSocket API、MCP server）
- `packages/app`：Expo 客户端（iOS、Android、Web）
- `packages/cli`：用于 daemon 和 agent 工作流的 `paseo` CLI
- `packages/desktop`：Electron 桌面 app
- `packages/relay`：daemon 和客户端使用的中继传输与端到端加密包
- `packages/website`：营销站点和文档（`paseo.sh`）

常用命令：

```bash
# 运行所有本地开发服务
npm run dev

# 单独运行某个界面
npm run dev:server
npm run dev:app
npm run dev:desktop
npm run dev:website

# 构建 server stack
npm run build:server

# 全仓库检查
npm run typecheck
```


## 相关项目

- [getpaseo/paseo-relay](https://github.com/getpaseo/paseo-relay) — 官方分布式 relay，使用 Elixir 编写
- [paseo-vscode](https://marketplace.visualstudio.com/items?itemName=hinnes.paseo-vscode) — VS Code 扩展

### 自托管 relay TLS

自托管 relay 默认使用 `ws://`，除非显式启用 TLS。对于 nginx 后面、监听 443 的 relay，可以这样启动 daemon：

```bash
PASEO_RELAY_ENDPOINT=127.0.0.1:8080 \
PASEO_RELAY_PUBLIC_ENDPOINT=relay.example.com:443 \
PASEO_RELAY_USE_TLS=true \
paseo daemon start
```

等价配置：

```json
{
  "daemon": {
    "relay": {
      "enabled": true,
      "endpoint": "127.0.0.1:8080",
      "publicEndpoint": "relay.example.com:443",
      "useTls": true
    }
  }
}
```

最小 nginx WebSocket 代理配置：

```nginx
server {
  listen 443 ssl;
  server_name relay.example.com;

  ssl_certificate /etc/letsencrypt/live/relay.example.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/relay.example.com/privkey.pem;

  location /ws {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
  }
}
```

## License

Apache-2.0
