# OpenClaw 项目详细介绍

## 一、项目定位与愿景

OpenClaw 是一个运行在用户自有设备上的个人AI助手。核心理念：

- **本地优先**：数据留在用户设备上
- **渠道无关**：支持 20+ 消息平台
- **隐私安全**：DM 配对机制、沙箱隔离
- **可扩展**：插件架构、技能系统

## 二、整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        外部消息渠道                              │
│  WhatsApp │ Telegram │ Slack │ Discord │ Signal │ iMessage │ ...│
└────────────────────────────┬────────────────────────────────────┘
                             │ (各渠道 SDK/协议)
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Gateway 控制平面                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐ │
│  │  HTTP Server │ │WebSocket Srv│ │ Channel Mgr │ │  Cron Svc │ │
│  │  (Hono)     │ │  (ws)       │ │             │ │           │ │
│  └──────┬──────┘ └──────┬──────┘ └──────┬──────┘ └─────┬─────┘ │
│         │               │               │              │        │
│         └───────────────┴───────────────┴──────────────┘        │
│                              │                                   │
│  ┌───────────────────────────┼───────────────────────────┐      │
│  │              RPC 方法层 (server-methods)              │      │
│  │  chat │ sessions │ config │ nodes │ cron │ browser    │      │
│  └───────────────────────────┼───────────────────────────┘      │
└──────────────────────────────┼──────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Agent 运行时                                │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐       │
│  │ Pi Embedded   │  │ System Prompt │  │ Tool Catalog  │       │
│  │ Runner        │  │ Builder       │  │               │       │
│  └───────┬───────┘  └───────────────┘  └───────────────┘       │
│          │                                                      │
│  ┌───────┴───────┐  ┌───────────────┐  ┌───────────────┐       │
│  │ Model Auth    │  │ Compaction    │  │ Sandbox       │       │
│  │ Profiles      │  │ (上下文压缩)  │  │ (Docker)      │       │
│  └───────────────┘  └───────────────┘  └───────────────┘       │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                     外部 AI 模型提供商                           │
│  OpenAI │ Anthropic │ Google │ Ollama │ Azure │ Bedrock │ ...  │
└─────────────────────────────────────────────────────────────────┘
```

## 三、核心模块详解

### 1. Gateway 控制平面 (src/gateway/)

Gateway 是整个系统的核心枢纽，负责：

- 消息路由与分发
- 会话管理
- 客户端连接（WebSocket）
- 渠道生命周期管理

#### 1.1 启动流程 (server.impl.ts)

```typescript
// 关键启动步骤
1. 读取配置文件 (~/.openclaw/openclaw.json)
2. 迁移遗留配置 (migrateLegacyConfig)
3. 验证配置有效性
4. 初始化插件自动启用
5. 准备 Secrets 运行时快照
6. 创建 Gateway 运行时状态
7. 启动渠道管理器 (ChannelManager)
8. 启动 WebSocket 服务器
9. 加载渠道插件
10. 启动 Cron 服务
11. 启动健康检查
12. 启动 Tailscale 暴露 (可选)
13. 启动 Control UI (Web 界面)
14. 启动发现服务 (Bonjour/mDNS)
```

#### 1.2 WebSocket 服务器 (server-ws-runtime.ts)

- **绑定地址策略**：loopback | lan | tailnet | auto
- **默认端口**：18789
- **认证**：令牌认证 + 速率限制
- **客户端类型**：CLI、WebChat、macOS App、iOS/Android Nodes

#### 1.3 RPC 方法层 (server-methods.ts)

Gateway 通过 WebSocket 暴露 RPC 方法：

| 方法类别 | 示例方法 | 功能 |
|---------|---------|------|
| chat.* | chat.send, chat.history, chat.abort | 消息发送、历史查询 |
| sessions.* | sessions.list, sessions.patch | 会话管理 |
| config.* | config.apply, config.patch | 配置管理 |
| nodes.* | nodes.list, nodes.invoke | 设备节点控制 |
| cron.* | cron.list, cron.add | 定时任务 |
| browser.* | browser.start, browser.snapshot | 浏览器控制 |
| channels.* | channels.status | 渠道状态 |

#### 1.4 渠道管理器 (server-channels.ts)

```typescript
type ChannelManager = {
  start(channelId, accountId): Promise<void>  // 启动渠道
  stop(channelId, accountId): Promise<void>   // 停止渠道
  restart(channelId, accountId): Promise<void> // 重启渠道
  getSnapshot(): ChannelRuntimeSnapshot       // 获取快照
}
```

每个渠道都有独立的：

- AbortController（优雅关闭）
- Promise 任务（运行时）
- 重启策略（指数退避，最多 10 次）

### 2. Agent 运行时 (src/agents/)

#### 2.1 Pi Embedded Runner (pi-embedded-runner/run.ts)

这是 Agent 的核心执行引擎，负责：

- 接收消息并调用 AI 模型
- 管理认证 Profile 的轮转和故障转移
- 处理上下文窗口溢出
- 执行工具调用

**关键流程**：

消息进入 → 解析认证 Profile → 构建 Payload → 调用 AI 模型 → 处理响应 → 工具执行 → 结果返回 → 更新会话历史

**故障转移机制**：

```typescript
const MAX_RUN_RETRY_ITERATIONS = 160;
const BASE_RUN_RETRY_ITERATIONS = 24;
const RUN_RETRY_ITERATIONS_PER_PROFILE = 8;

// 支持的故障转移类型
type FailoverReason = 
  | "auth"          // 认证失败
  | "billing"       // 账单问题
  | "rate-limit"    // 速率限制
  | "overload"      // 服务过载
  | "timeout"       // 超时
  | "context-overflow" // 上下文溢出
  | "compaction-failure"; // 压缩失败
```
<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">OpenClaw 中有两种 Agent 运行时类型：</p><h2 style="box-sizing: border-box; border: 0px solid; margin: 2rem 0px 0.75rem; padding: 0px; font-size: 14px; font-weight: 500; color: rgb(23, 23, 23); line-height: 21px; font-family: Inter, &quot;Inter Fallback&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Pi Agent (Embedded) vs ACP Agent</h2><h3 style="box-sizing: border-box; border: 0px solid; margin: 2rem 0px 0.75rem; padding: 0px; font-size: 14px; font-weight: 500; color: rgb(23, 23, 23); line-height: 21px; font-family: Inter, &quot;Inter Fallback&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1. Pi Agent (Embedded)</h3><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">配置：</strong></p><div data-component="markdown-code" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; position: relative; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="shiki OpenCode" style="box-sizing: border-box; border-width: 0.666667px; border-style: solid; border-color: rgb(219, 219, 219); border-image: none 100% / 1 / 0 stretch; margin: 2rem 0px; padding: 8px 12px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 13px; scrollbar-width: none; overflow: auto; border-radius: 6px; background-color: rgb(252, 252, 252); color: rgb(111, 111, 111);"><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em;"><span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">runtime</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">{</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">  type</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"embedded"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(122, 122, 122);">  // 默认</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">}</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"></span></code></pre><button type="button" data-component="icon-button" data-variant="secondary" data-size="small" data-slot="markdown-copy-button" aria-label="复制" data-tooltip="复制" style="box-sizing: border-box; border-width: 0.666667px; border-style: solid; border-color: rgb(219, 219, 219); border-image: none 100% / 1 / 0 stretch; margin: 0px; padding: 0px; font: inherit; letter-spacing: inherit; color: rgb(23, 23, 23); opacity: 0; background-color: rgb(248, 248, 248); border-radius: 4px; appearance: button; user-select: none; aspect-ratio: 1 / 1; flex-shrink: 0; justify-content: center; align-items: center; text-decoration: none; display: inline-flex; box-shadow: none; width: 20px; height: 20px; z-index: 1; transition: opacity 0.15s; position: absolute; top: 4px; right: 4px;"></button></div><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">特点：</strong></p><ul style="box-sizing: border-box; border: 0px solid; margin: 0.5rem 0px 1rem; padding: 0px 0px 0px 1.5rem; list-style: outside disc; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">嵌入式运行</strong>：Agent 直接运行在 OpenClaw Gateway 进程内</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">使用 Pi SDK</strong>：<code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em; color: rgb(0, 206, 185); font-weight: 500;">@mariozechner/pi-agent-core</code><span> </span>+<span> </span><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em; color: rgb(0, 206, 185); font-weight: 500;">@mariozechner/pi-coding-agent</code></li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">本地执行</strong>：工具调用直接在主机执行</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">会话管理</strong>：通过<span> </span><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em; color: rgb(0, 206, 185); font-weight: 500;">SessionManager</code><span> </span>管理会话历史</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">上下文压缩</strong>：内置自动压缩机制</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">完整工具集</strong>：可访问所有 OpenClaw 工具（browser, canvas, nodes 等）</li></ul><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">适用场景：</strong></p><ul style="box-sizing: border-box; border: 0px solid; margin: 0.5rem 0px 1rem; padding: 0px 0px 0px 1.5rem; list-style: outside disc; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">默认的 Agent 运行时</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">需要访问本地文件系统</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">需要浏览器控制、节点操作等</li></ul><hr style="box-sizing: border-box; border: none; margin: 2.5rem 0px; padding: 0px; height: 0px; color: inherit; font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h3 style="box-sizing: border-box; border: 0px solid; margin: 2rem 0px 0.75rem; padding: 0px; font-size: 14px; font-weight: 500; color: rgb(23, 23, 23); line-height: 21px; font-family: Inter, &quot;Inter Fallback&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. ACP Agent</h3><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">配置：</strong></p><div data-component="markdown-code" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; position: relative; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="shiki OpenCode" style="box-sizing: border-box; border-width: 0.666667px; border-style: solid; border-color: rgb(219, 219, 219); border-image: none 100% / 1 / 0 stretch; margin: 2rem 0px; padding: 8px 12px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 13px; scrollbar-width: none; overflow: auto; border-radius: 6px; background-color: rgb(252, 252, 252); color: rgb(111, 111, 111);"><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em;"><span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">runtime</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">{</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">  type</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"acp"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">  acp</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(138, 111, 0);">    agent</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"codex"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,      </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(122, 122, 122);">// ACP harness ID (codex, claude, gemini)</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(23, 23, 23);">    backend</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">?:</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);"> "cloud"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,   </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(122, 122, 122);">// 后端 override</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(23, 23, 23);">    mode</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">?:</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);"> "persistent"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">, </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(122, 122, 122);">// 持久或单次</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(23, 23, 23);">    cwd</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">?:</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);"> "/path"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(122, 122, 122);">        // 工作目录</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">  }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">}</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"></span></code></pre><button type="button" data-component="icon-button" data-variant="secondary" data-size="small" data-slot="markdown-copy-button" aria-label="复制" data-tooltip="复制" style="box-sizing: border-box; border-width: 0.666667px; border-style: solid; border-color: rgb(219, 219, 219); border-image: none 100% / 1 / 0 stretch; margin: 0px; padding: 0px; font: inherit; letter-spacing: inherit; color: rgb(23, 23, 23); opacity: 0; background-color: rgb(248, 248, 248); border-radius: 4px; appearance: button; user-select: none; aspect-ratio: 1 / 1; flex-shrink: 0; justify-content: center; align-items: center; text-decoration: none; display: inline-flex; box-shadow: none; width: 20px; height: 20px; z-index: 1; transition: opacity 0.15s; position: absolute; top: 4px; right: 4px;"></button></div><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">特点：</strong></p><ul style="box-sizing: border-box; border: 0px solid; margin: 0.5rem 0px 1rem; padding: 0px 0px 0px 1.5rem; list-style: outside disc; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">外部 harness</strong>：通过 Agent Client Protocol (ACP) 连接外部 AI harness</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">外部执行</strong>：Agent 运行在外部进程（Codex、Claude CLI 等）</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">沙箱限制</strong>：不支持沙箱会话（sandboxed sessions）</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">受限工具</strong>：工具通过 ACP 桥接转发</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">会话模式</strong>：支持<span> </span><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em; color: rgb(0, 206, 185); font-weight: 500;">persistent</code>（持久）或<span> </span><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em; color: rgb(0, 206, 185); font-weight: 500;">oneshot</code>（单次）</li></ul><p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">适用场景：</strong></p><ul style="box-sizing: border-box; border: 0px solid; margin: 0.5rem 0px 1rem; padding: 0px 0px 0px 1.5rem; list-style: outside disc; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">使用外部 CLI 工具（Claude CLI、Codex CLI）</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">需要特定外部 harness 功能</li><li style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 0.5rem; padding: 0px;">测试/开发特定 harness</li></ul><hr style="box-sizing: border-box; border: none; margin: 2.5rem 0px; padding: 0px; height: 0px; color: inherit; font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h3 style="box-sizing: border-box; border: 0px solid; margin: 2rem 0px 0.75rem; padding: 0px; font-size: 14px; font-weight: 500; color: rgb(23, 23, 23); line-height: 21px; font-family: Inter, &quot;Inter Fallback&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">关键区别</h3>
特性 | Pi Agent (embedded) | ACP Agent
-- | -- | --
运行时 | Gateway 内嵌 | 外部 harness
工具执行 | 本地直接执行 | 通过 ACP 转发
沙箱支持 | ✅ 支持 | ❌ 不支持
会话持久 | SQLite | 外部 harness
上下文压缩 | 自动 | 依赖外部
浏览器控制 | ✅ 支持 | ❌ 不支持

<p style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 1rem; padding: 0px; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-weight: 500; color: rgb(23, 23, 23);">配置示例：</strong></p><div data-component="markdown-code" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; position: relative; color: rgb(23, 23, 23); font-family: Inter, &quot;Inter Fallback&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(252, 252, 252); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre class="shiki OpenCode" style="box-sizing: border-box; border-width: 0.666667px; border-style: solid; border-color: rgb(219, 219, 219); border-image: none 100% / 1 / 0 stretch; margin: 2rem 0px; padding: 8px 12px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 13px; scrollbar-width: none; overflow: auto; border-radius: 6px; background-color: rgb(252, 252, 252); color: rgb(111, 111, 111);"><code style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; font-family: &quot;IBM Plex Mono&quot;, &quot;IBM Plex Mono Fallback&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-feature-settings: &quot;ss01&quot;; font-variation-settings: normal; font-size: 1em;"><span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">{</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">  "agents"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">    "list"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: [</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">      {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">        "id"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"main"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">        "default"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 123, 128);">true</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">        "runtime"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: { </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"type"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"embedded"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);"> }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">      },</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">      {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">        "id"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"codex-session"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">        "runtime"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">          "type"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"acp"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">          "acp"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: {</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">            "agent"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"codex"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">,</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">            "mode"</span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">: </span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(0, 206, 185);">"persistent"</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">          }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">        }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">      }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">    ]</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">  }</span></span>
<span class="line" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; color: rgb(111, 111, 111);">}</span></span></code></pre></div><!--EndFragment-->
</body>
</html>
#### 2.2 会话模型

**会话键 (Session Key) 格式**：

```
{agentId}:{channel}:{accountId}:{peerId}
```

**会话类型**：

- **main** - 主会话（直接聊天）
- **group** - 群组会话（可隔离）
- **per-peer** - 每个联系人独立会话
- **per-channel-peer** - 每渠道每联系人独立会话

#### 2.3 系统提示词构建 (system-prompt.ts)

系统提示词由多个模块化部分组成：

```typescript
// 提示词构建模块
1. 身份部分 (Identity)
   - 助手名称、角色
   - 授权发送者列表

2. 时间部分 (Time)
   - 用户时区
   - 当前时间

3. 技能部分 (Skills)
   - 可用技能列表
   - 技能选择规则

4. 记忆部分 (Memory)
   - 记忆搜索工具说明
   - 引用模式

5. 工具部分 (Tools)
   - 可用工具列表
   - 工具使用规则

6. 安全部分 (Security)
   - 执行策略
   - 沙箱规则
```

**提示词模式**：

- **full** - 完整提示词（主 Agent）
- **minimal** - 精简提示词（子 Agent）
- **none** - 仅基本身份

#### 2.4 上下文压缩 (compaction.ts)

当会话历史超过上下文窗口时，自动触发压缩：

```typescript
// 压缩策略
const BASE_CHUNK_RATIO = 0.4;    // 基础块比例
const MIN_CHUNK_RATIO = 0.15;    // 最小块比例
const SAFETY_MARGIN = 1.2;       // 20% 安全边际

// 必须保留的内容
- 活跃任务及其状态
- 批量操作进度
- 用户最近的请求
- 决策及其理由
- TODO、开放问题、约束
- 承诺的后续行动
```

#### 2.5 模型目录 (model-catalog.ts)

**支持的模型提供商**：

- OpenAI (GPT-5.4, GPT-5.4-Pro)
- Anthropic (Claude)
- Google (Gemini)
- Ollama (本地模型)
- Azure OpenAI
- AWS Bedrock
- 更多...

**模型发现机制**：

```typescript
type ModelCatalogEntry = {
  id: string;           // 模型 ID
  name: string;         // 显示名称
  provider: string;     // 提供商
  contextWindow?: number; // 上下文窗口大小
  reasoning?: boolean;  // 是否支持推理
  input?: ModelInputType[]; // 支持的输入类型
};
```

#### 2.6 认证 Profile (auth-profiles.ts)

**支持多种认证方式**：

- API Key
- OAuth
- Token
- Device Code
- 自定义

**Profile 轮转逻辑**：

```typescript
// 优先级：最后使用时间 → 配置顺序 → 冷却状态
1. 排除冷却中的 Profile
2. 按最后使用时间排序
3. 应用配置的顺序覆盖
4. 标记使用并更新状态
```

### 3. 消息路由系统 (src/routing/)

#### 3.1 路由解析 (resolve-route.ts)

根据消息上下文决定路由到哪个 Agent：

```typescript
type ResolveAgentRouteInput = {
  channel: string;        // 消息渠道
  accountId?: string;     // 账户 ID
  peer?: RoutePeer;       // 对端信息
  parentPeer?: RoutePeer; // 父级对端（线程）
  guildId?: string;       // Discord 服务器 ID
  teamId?: string;        // Slack 团队 ID
  memberRoleIds?: string[]; // Discord 角色 ID
};
```

**路由匹配优先级**：

1. binding.peer - 精确对端绑定
2. binding.peer.parent - 父级对端绑定
3. binding.guild+roles - 服务器+角色绑定
4. binding.guild - 服务器绑定
5. binding.team - 团队绑定
6. binding.account - 账户绑定
7. binding.channel - 渠道绑定
8. default - 默认路由

### 4. 渠道插件系统 (src/channels/plugins/)

#### 4.1 插件接口 (types.plugin.ts)

每个渠道插件必须实现：

```typescript
type ChannelPlugin = {
  id: ChannelId;                    // 渠道 ID
  meta: ChannelMeta;                // 元数据
  capabilities: ChannelCapabilities; // 能力声明
  
  // 可选适配器
  config?: ChannelConfigAdapter;     // 配置
  setup?: ChannelSetupAdapter;       // 设置
  pairing?: ChannelPairingAdapter;   // 配对
  security?: ChannelSecurityAdapter; // 安全
  groups?: ChannelGroupAdapter;      // 群组
  mentions?: ChannelMentionAdapter;  // 提及
  outbound?: ChannelOutboundAdapter; // 出站
  status?: ChannelStatusAdapter;     // 状态
  messaging?: ChannelMessagingAdapter; // 消息
  streaming?: ChannelStreamingAdapter; // 流式
  threading?: ChannelThreadingAdapter; // 线程
  agentTools?: ChannelAgentToolFactory; // Agent 工具
};
```

#### 4.2 支持的渠道

| 渠道 | 目录 | SDK/协议 |
|------|------|----------|
| WhatsApp | extensions/whatsapp/ | Baileys |
| Telegram | extensions/telegram/ | grammY |
| Slack | extensions/slack/ | Bolt |
| Discord | extensions/discord/ | discord.js |
| Signal | extensions/signal/ | signal-cli |
| iMessage | extensions/imessage/ | imsg |
| BlueBubbles | extensions/bluebubbles/ | HTTP API |
| Microsoft Teams | extensions/msteams/ | Bot Framework |
| Matrix | extensions/matrix/ | matrix-js-sdk |
| IRC | extensions/irc/ | irc-framework |
| Feishu | extensions/feishu/ | Lark SDK |
| LINE | extensions/line/ | LINE SDK |
| Mattermost | extensions/mattermost/ | REST API |
| Nextcloud Talk | extensions/nextcloud-talk/ | REST API |
| Nostr | extensions/nostr/ | nostr-tools |
| Synology Chat | extensions/synology-chat/ | REST API |
| Tlon | extensions/tlon/ | Tlon API |
| Twitch | extensions/twitch/ | tmi.js |
| Zalo | extensions/zalo/ | REST API |
| Zalo Personal | extensions/zalouser/ | 自定义协议 |

### 5. 工具系统 (src/agents/tools/)

#### 5.1 工具目录 (tool-catalog.ts)

**工具分类**：

| 分类 | 工具 | 说明 |
|------|------|------|
| 文件系统 | read, write, edit, apply_patch | 文件操作 |
| 运行时 | exec, process | 命令执行、进程管理 |
| Web | web_search, web_fetch | 网络搜索、内容获取 |
| 记忆 | memory_search, memory_get | 语义搜索、记忆读取 |
| 会话 | sessions_list, sessions_history, sessions_send, sessions_spawn, sessions_yield | 会话间通信 |
| UI | browser, canvas | 浏览器控制、画布操作 |
| 消息 | message | 消息发送 |
| 自动化 | cron, gateway | 定时任务、网关控制 |
| 设备 | nodes | 设备节点操作 |
| Agent | agents_list, subagents | Agent 管理 |
| 媒体 | image, tts | 图像理解、文本转语音 |

#### 5.2 工具配置档 (ToolProfileId)

```typescript
type ToolProfileId = "minimal" | "coding" | "messaging" | "full";

// minimal: 基本状态查询
// coding: 文件、运行时、Web、记忆、会话工具
// messaging: 消息、会话工具
// full: 所有工具
```

### 6. 安全模型 (src/security/)

#### 6.1 DM 配对机制

```typescript
// 默认策略
dmPolicy = "pairing"  // 未知发送者需要配对码

// 配对流程
1. 未知发送者发送消息
2. 系统返回配对码
3. 所有者批准: openclaw pairing approve <channel> <code>
4. 发送者添加到允许列表
```

#### 6.2 沙箱隔离

```typescript
// 沙箱配置
agents.defaults.sandbox.mode = "non-main"  // 非主会话使用沙箱

// 沙箱工具策略
allowlist: bash, process, read, write, edit, sessions_*
denylist: browser, canvas, nodes, cron, discord, gateway
```

#### 6.3 审计系统

- 配置审计 (audit.ts)
- 文件系统审计 (audit-fs.ts)
- 工具策略审计 (audit-tool-policy.ts)
- 渠道元数据审计 (channel-metadata.ts)

### 7. 插件系统 (src/plugins/)

#### 7.1 插件类型

```typescript
type PluginKind = "memory" | "context-engine";

// 插件能力
- 注册工具 (registerTools)
- 注册钩子 (registerHooks)
- 提供配置 (configSchema)
- 扩展 CLI (extendCli)
- 提供 HTTP 处理 (httpHandlers)
```

#### 7.2 插件生命周期

1. **发现 (discovery)**
   - 扫描内置插件
   - 扫描扩展目录
   - 扫描 npm 包

2. **加载 (loader)**
   - 读取插件清单
   - 验证配置
   - 初始化运行时

3. **启用 (enable)**
   - 应用配置
   - 注册工具和钩子
   - 连接事件

4. **运行 (runtime)**
   - 工具执行
   - 钩子触发
   - 状态管理

### 8. 媒体处理 (src/media/)

#### 8.1 支持的媒体类型

- **图像**: JPEG, PNG, GIF, WebP
- **音频**: MP3, WAV, OGG, M4A
- **视频**: MP4, WebM
- **文档**: PDF

#### 8.2 处理流程

1. 输入文件检测 (input-files.ts)
2. MIME 类型嗅探 (mime.ts)
3. 大小限制检查 (media-limits.ts)
4. 图像操作 (image-ops.ts)
   - 缩放
   - 格式转换
   - 压缩
5. 音频处理 (audio.ts)
   - 标签提取
   - 格式转换
6. PDF 提取 (pdf-extract.ts)
7. 临时文件管理 (temp-files.ts)

### 9. WebSocket 协议 (src/gateway/protocol/)

#### 9.1 协议帧类型

```typescript
// 请求帧
{
  id: string;        // 请求 ID
  method: string;    // RPC 方法名
  params?: unknown;  // 参数
}

// 响应帧
{
  id: string;        // 对应请求 ID
  result?: unknown;  // 成功结果
  error?: {          // 错误信息
    code: number;
    message: string;
  };
}

// 事件帧
{
  event: string;     // 事件名
  payload: unknown;  // 事件数据
}
```

#### 9.2 连接角色

```typescript
type GatewayRole = "operator" | "node" | "viewer";

// operator: 完全控制权限
// node: 设备节点权限（受限）
// viewer: 只读权限
```

### 10. 子 Agent 系统 (src/agents/subagent-*.ts)

#### 10.1 子 Agent 注册表

```typescript
type SubagentRegistry = {
  spawn(params): Promise<string>;      // 生成子 Agent
  steer(id, message): Promise<void>;   // 引导子 Agent
  cancel(id): Promise<void>;           // 取消子 Agent
  getStatus(id): SubagentStatus;       // 获取状态
};
```

#### 10.2 生命周期事件

```typescript
// 事件类型
- spawn        // 生成
- start        // 开始执行
- message      // 消息
- tool-call    // 工具调用
- tool-result  // 工具结果
- completion   // 完成
- error        // 错误
- cancel       // 取消
```

### 11. 配置系统 (src/config/)

#### 11.1 配置文件结构

```json
{
  // Agent 配置
  "agent": {
    "model": "anthropic/claude-opus-4-6",
  },
  
  // 渠道配置
  "channels": {
    "telegram": {
      "botToken": "...",
    },
    "discord": {
      "token": "...",
    },
  },
  
  // Gateway 配置
  "gateway": {
    "bind": "loopback",
    "port": 18789,
    "auth": {
      "mode": "token",
    },
    "tailscale": {
      "mode": "off",
    },
  },
  
  // Agent 默认值
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
      },
      "workspace": "~/.openclaw/workspace",
    },
    "list": [
      {
        "id": "main",
        "default": true,
        "model": "anthropic/claude-opus-4-6",
      },
    ],
  },
  
  // 插件配置
  "plugins": {
    "enabled": ["memory-core"],
  },
}
```

### 12. CLI 系统 (src/cli/)

#### 12.1 主要命令

```bash
# 初始化
openclaw onboard [--install-daemon]

# Gateway 管理
openclaw gateway run [--port 18789] [--bind loopback]
openclaw gateway status [--deep]

# Agent 交互
openclaw agent --message "..." [--thinking high]
openclaw agent --mode rpc --json

# 消息发送
openclaw message send --to +1234567890 --message "..."

# 渠道管理
openclaw channels status
openclaw channels login

# 配对管理
openclaw pairing approve <channel> <code>

# 会话管理
openclaw sessions list
openclaw sessions patch <key> --thinking-level high

# 定时任务
openclaw cron list
openclaw cron add --schedule "0 9 * * *" --message "..."

# 技能管理
openclaw skills list
openclaw skills install <skill>

# 健康检查
openclaw doctor

# 更新
openclaw update [--channel stable|beta|dev]
```

## 四、数据流详解

### 4.1 消息处理完整流程

1. **消息接收**
   - 渠道插件接收原始消息
   - 解析消息内容（文本、附件、元数据）
   - 标准化为内部格式

2. **路由决策**
   - 解析发送者身份
   - 检查允许列表
   - 解析路由规则
   - 确定目标 Agent 和会话

3. **会话管理**
   - 加载或创建会话
   - 加载会话历史
   - 应用会话配置（thinking level, model 等）
   - 准备上下文

4. **Agent 执行**
   - 构建系统提示词
   - 准备工具列表
   - 调用 AI 模型
   - 处理工具调用
   - 生成响应

5. **响应处理**
   - 格式化响应
   - 分块（如果需要）
   - 应用渠道特定格式
   - 发送回渠道

### 4.2 工具执行流程

1. **模型请求工具调用**
   - 解析工具名称和参数
   - 验证工具可用性

2. **工具策略检查**
   - 检查沙箱策略
   - 检查权限
   - 检查速率限制

3. **工具执行**
   - 本地工具：直接执行
   - 远程工具：通过节点执行
   - 沙箱工具：在 Docker 中执行

4. **结果处理**
   - 格式化结果
   - 截断过大的结果
   - 返回给模型

## 五、关键技术栈

| 层次 | 技术 | 用途 |
|------|------|------|
| 运行时 | Node.js ≥22 | 主运行时 |
| 语言 | TypeScript (ESM) | 开发语言 |
| HTTP 服务器 | Hono | HTTP API |
| WebSocket | ws | 实时通信 |
| CLI 框架 | Commander.js | 命令行界面 |
| 测试 | Vitest + V8 | 测试框架 |
| 格式化 | oxfmt | 代码格式化 |
| Linting | oxlint | 代码检查 |
| 浏览器控制 | Playwright | 浏览器自动化 |
| 图像处理 | sharp | 图像操作 |
| 数据库 | SQLite | 本地存储 |
| 容器 | Docker | 沙箱隔离 |
| 网络 | Tailscale | 远程访问 |

## 六、扩展性设计

### 6.1 插件扩展

```typescript
// 创建自定义插件
export default {
  id: "my-plugin",
  name: "My Plugin",
  
  registerTools(ctx) {
    return [
      {
        id: "my-tool",
        description: "My custom tool",
        parameters: { /* schema */ },
        execute: async (params) => { /* logic */ },
      },
    ];
  },
  
  registerHooks(ctx) {
    return [
      {
        event: "before-agent-start",
        handler: async (event) => { /* logic */ },
      },
    ];
  },
};
```

### 6.2 渠道扩展

```typescript
// 创建自定义渠道
export const myChannelPlugin: ChannelPlugin = {
  id: "my-channel",
  meta: { name: "My Channel" },
  capabilities: { messaging: true },
  
  async setup(ctx) {
    // 初始化连接
  },
  
  messaging: {
    async send(message) {
      // 发送消息
    },
  },
};
```

## 七、部署模式

### 7.1 本地部署

```bash
# 直接运行
npm install -g openclaw@latest
openclaw onboard --install-daemon

# Gateway 作为守护进程
# macOS: launchd
# Linux: systemd
```

### 7.2 Docker 部署

```bash
# 使用 Docker Compose
docker-compose up -d

# 或直接运行
docker run -d \
  -v ~/.openclaw:/root/.openclaw \
  -p 18789:18789 \
  openclaw/openclaw:latest
```

### 7.3 远程部署

```bash
# Gateway 在 Linux 服务器
# 客户端通过 Tailscale/SSH 连接

# 配置 Tailscale 暴露
gateway.tailscale.mode = "serve"  # 或 "funnel"
```

## 八、性能优化

### 8.1 上下文管理

- 智能压缩：保留关键上下文，压缩历史对话
- 历史限制：可配置的消息历史窗口
- Token 估算：预估 Token 使用，避免溢出

### 8.2 并发控制

- 会话级并发：每个会话独立执行
- 工具级并发：工具调用并行执行
- 渠道级并发：多渠道同时运行

### 8.3 缓存机制

- 模型目录缓存：减少重复发现
- 配置快照缓存：避免频繁读取
- 健康检查缓存：减少探针开销

---

## 总结

以上是 OpenClaw 项目的详细介绍，涵盖了：

### 核心架构：

- **Gateway 控制平面**（HTTP + WebSocket）
- **Agent 运行时**（Pi Embedded Runner）
- **消息路由系统**
- **渠道插件架构**

### 关键模块：

- **会话管理和上下文压缩**
- **模型认证 Profile 轮转**
- **工具系统**（20+ 内置工具）
- **安全模型**（DM 配对、沙箱隔离）
- **插件和技能系统**

### 技术特点：

- **支持 20+ 消息渠道**
- **多模型提供商支持**
- **本地优先、隐私安全**
- **可扩展的插件架构**