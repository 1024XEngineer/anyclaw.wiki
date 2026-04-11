# AnyClaw 架构设计文档

> 目标：
> AnyClaw 的目标，是构建一个本地优先、可控执行、可扩展协作的 AI Agent 系统。用户只需要面向一个主 Agent 提出任务，系统就在背后统一完成多入口接入、上下文管理、请求路由、模型选择、工具调用以及主/子代理协作，并最终把结果回流给用户。它要解决的不是“让 AI 更会聊天”，而是“让 AI 真正能够在真实工作区和真实渠道中完成任务”。

## 1. 总体架构

### 1.1 大模块划分

| 大模块 | 功能 | 对应代码 |
|---|---|---|
| 输入层 | 接收 CLI 命令、渠道消息和外部输入，并转换成系统可继续处理的标准请求 | `cmd/anyclaw/` `pkg/channel/` `pkg/channels/` `extensions/` |
| 网关层 | 提供 HTTP、WebSocket、Webhook 等统一入口，并维护会话、任务、审批和运行时池 | `pkg/gateway/` |
| 路由层 | 决定请求进入哪个 session、workspace、任务路径、模型路径和主代理入口 | `pkg/channels/routing.go` `pkg/routing/router.go` `pkg/routing/routing.go` `pkg/gateway/runtimes.go` `pkg/gateway/gateway.go` `pkg/agent/agent.go` |
| 能力层 | 提供技能、工具、MCP、LLM 等统一能力接口 | `pkg/skills/` `pkg/tools/` `pkg/mcp/` `pkg/llm/` `pkg/providers/` |
| 运行层 | 装配运行时容器，并以 Main Agent 为中心驱动主/子代理和多代理运行闭环 | `pkg/runtime/` `pkg/agent/` `pkg/orchestrator/` |
| 插件与扩展层 | 负责插件和扩展的加载、注册与接入，把外部能力挂入系统 | `pkg/plugin/` `pkg/extension/` `plugins/` `extensions/` |
| 状态与治理层（含运维） | 提供配置、密钥、记忆、结构化数据、审计、策略、沙箱边界，以及日志、健康检查、定时任务、引导和诊断能力 | `pkg/config/` `pkg/secrets/` `pkg/memory/` `pkg/qmd/` `pkg/audit/` `pkg/security/` `pkg/tools/policy.go` `pkg/tools/sandbox.go` `pkg/observability/` `pkg/cron/` `pkg/setup/`<br /> |

<img width="1257" height="724" alt="微信图片_20260411213913_1422_1781" src="https://github.com/user-attachments/assets/7b517c15-9545-459d-96b0-1496131f7b26" />

## 2. 大模块架构

### 2.1 输入层

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| CLI 入口 | 接收本地命令，启动交互模式、任务模式或 gateway 模式 | `cmd/anyclaw/` |
| 渠道适配器 | 接收 Telegram、Slack、Discord、WhatsApp、Signal 等外部消息 | `pkg/channels/` `extensions/` |
| 渠道抽象与管理 | 对不同渠道做统一抽象和管理，形成统一输入对象 | `pkg/channel/` |
| 输入标准化 | 把用户命令、消息来源、线程信息等整理成后续可路由请求 | `pkg/channels/` `pkg/channel/` |

**用户故事**
作为用户，我希望系统能够把 CLI 命令、渠道消息和外部输入统一整理成标准请求对象，这样不同来源的输入都能用同一套后续处理流程进入系统，而不需要我关心底层接入差异。

**为什么这样设计**
输入层单独拆出来，是为了先解决“入口异构”问题。系统面对的不是单一前端，而是 CLI、Web UI、Webhook、IM 渠道等多种来源，如果不先在最前面统一输入格式，后面的网关、路由和运行层就会反复处理来源差异，架构会变得非常耦合。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 输入层整体 | 把“不同入口的协议差异”挡在系统最前面，避免后续层重复适配 | 统一承接 CLI、网页和外部渠道输入 |
| CLI 入口 | CLI 是本地调试、开发测试和直接执行的最低成本入口，需要独立保留 | 让系统具备本地可控、快速启动的使用方式 |
| 渠道适配器 | Telegram、Slack、微信等协议格式都不同，必须单独适配 | 负责把外部渠道消息转换成系统可识别的数据 |
| 渠道抽象与管理 | 只做适配还不够，还需要统一管理渠道生命周期和公共接口 | 让不同渠道在系统内部拥有一致的管理方式 |
| 输入标准化 | 如果没有统一请求对象，下游模块就无法共用一套处理链路 | 把来源、线程、用户、文本等信息整理成标准请求 |





#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph SRC[输入来源]
        U[用户/外部系统]
    end

    subgraph INPUT[输入层小模块]
        direction TB
        CLI[CLI 入口]
        CH[渠道适配器]
        CM[渠道抽象与管理]
        NORM[输入标准化]
    end

    subgraph NEXT[后续层]
        GW[网关层]
    end

    U -->|本地命令| CLI
    U -->|渠道消息/事件| CH
    CH -->|适配协议| CM
    CLI -->|转换请求| NORM
    CM -->|统一输入对象| NORM
    NORM -->|标准请求| GW
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    actor U as 用户/外部系统
    participant CLI as CLI 入口
    participant CH as 渠道适配器
    participant CM as 渠道抽象与管理
    participant NORM as 输入标准化
    participant GW as 网关层

    alt CLI 输入
        U->>CLI: 提交命令/参数
        CLI->>NORM: 转换为标准请求
    else 渠道输入
        U->>CH: 发送消息/事件
        CH->>CM: 适配渠道协议
        CM->>NORM: 统一输入对象
    end
    NORM->>GW: 交付标准请求
```

### 2.2 网关层

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| Gateway Server | 提供 HTTP、WebSocket、Webhook 和控制面入口 | `pkg/gateway/gateway.go` |
| Store | 持久化 session、task、approval、event、tool、audit 等状态 | `pkg/gateway/state.go` |
| SessionManager | 管理会话生命周期和消息历史 | `pkg/gateway/state.go` |
| TaskManager | 管理任务创建、步骤推进、审批等待和执行结果 | `pkg/gateway/tasks.go` |
| RuntimePool | 按 agent、org、project、workspace 复用和创建 runtime | `pkg/gateway/runtimes.go` |
| Approval/Auth/RateLimit | 提供审批、鉴权和限流等网关治理能力 | `pkg/gateway/approvals.go` `pkg/gateway/auth.go` `pkg/gateway/middleware/` |

**用户故事**
作为用户，我希望系统在请求进入后能够自动完成鉴权、审批检查、会话建立、任务记录和运行时分配，这样我不需要手动维护 session、task 或执行上下文，系统也能稳定地承接多入口请求。

**为什么这样设计**
网关层单独存在，是因为系统不能把“接入治理”和“任务执行”混在一起。接入阶段更关心的是请求能不能进入系统、属于哪个会话、是否需要审批，以及是否可以复用已有运行时，这些都应该在进入真正执行逻辑之前完成。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 网关层整体 | 把“接入治理”从“智能执行”中剥离，保证系统入口稳定可控 | 统一承接请求、建立状态并向下游交付 |
| Gateway Server | 不同传输协议都要有统一入口，否则接口会散落在各处 | 提供 HTTP、WebSocket、Webhook 和控制面入口 |
| Store | 会话、任务、审批、事件都需要持久化，不能只存在内存里 | 提供系统级状态存储能力 |
| SessionManager | 会话连续性和任务推进不是同一种状态，需要分开管理 | 维护对话历史和会话生命周期 |
| TaskManager | 任务往往是多步骤的，需要独立跟踪执行和审批过程 | 管理任务创建、推进、结果沉淀 |
| RuntimePool | 每个请求都重新初始化 runtime 成本太高 | 复用运行时实例，降低启动与装配开销 |
| Approval/Auth/RateLimit | 风险控制必须发生在执行前，而不是执行后补救 | 提供鉴权、审批、限流等网关治理能力 |

#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph UP[上游]
        IN[输入层]
    end

    subgraph CORE[网关层小模块]
        direction TB
        CTRL[Approval/Auth/RateLimit]
        GW[Gateway Server]
        STORE[Store]
        SESSION[SessionManager]
        TASK[TaskManager]
        POOL[RuntimePool]
    end

    subgraph DOWN[下游]
        ROUTE[路由层]
    end

    IN -->|请求进入| CTRL
    CTRL -->|放行请求| GW
    GW -->|读写控制面状态| STORE
    STORE -->|支撑会话管理| SESSION
    STORE -->|支撑任务管理| TASK
    GW -->|获取/复用 runtime| POOL
    SESSION -->|会话上下文| ROUTE
    TASK -->|任务上下文| ROUTE
    POOL -->|运行时实例| ROUTE
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    participant IN as 输入层
    participant CTRL as Approval/Auth/RateLimit
    participant GW as Gateway Server
    participant SESSION as SessionManager
    participant TASK as TaskManager
    participant STORE as Store
    participant POOL as RuntimePool
    participant ROUTE as 路由层

    IN->>CTRL: 请求进入
    CTRL->>GW: 鉴权/审批/限流后放行
    GW->>SESSION: 建立或查询 session
    SESSION->>STORE: 读写会话状态
    GW->>TASK: 建立或查询 task
    TASK->>STORE: 读写任务状态
    GW->>POOL: 获取或创建 runtime
    GW->>ROUTE: 交付路由请求
```

### 2.3 路由层

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| 渠道路由 | 决定 session key、queue mode、agent、workspace 等渠道侧路由结果 | `pkg/channels/routing.go` |
| 请求路由 | 决定普通对话、任务执行、workflow 或低 token 路径 | `pkg/routing/router.go` |
| 模型路由 | 根据请求内容选择更适合的 provider/model 路径，平衡速度、成本和推理强度 | `pkg/routing/routing.go` |
| 代理接入路由 | 根据路由结果命中或创建目标 runtime，并把请求交给 Main Agent 入口；是否委托子代理由 Main Agent 自身决定 | `pkg/gateway/runtimes.go` `pkg/gateway/gateway.go` `pkg/agent/agent.go` |

**用户故事**
作为用户，我希望系统能够根据渠道上下文、请求内容和模型策略，自动决定消息进入哪个 session 和 workspace、请求走哪条执行路径、以及优先使用哪类模型，这样我不需要手动选择会话上下文、workflow 或推理模型。

**为什么这样设计**
路由层单独拆出来，是为了让“请求怎么走”与“请求怎么做”分离。这样系统在进入运行层之前，就能先把请求归到正确的 session、workspace 和入口路径，避免 Main Agent 一上来就处理所有接入决策。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 路由层整体 | 把入口决策从执行决策里剥离，减少运行层负担 | 决定请求进入哪个上下文、走哪条路径、用哪类模型并最终交给哪个入口 |
| 渠道路由 | 不同来源对应不同 session/workspace 规则，需要先分流 | 生成 session key、queue mode、workspace 等基础路由结果 |
| 请求路由 | 同样是输入消息，不一定都走普通对话路径 | 判断是走对话、workflow、低 token 路径还是任务执行路径 |
| 模型路由 | 不同请求的推理强度和成本要求不同，不应统一走同一模型 | 为当前请求选择更合适的 provider/model 组合 |
| 代理接入路由 | 运行层需要一个明确统一的入口，而不是任意模块都能直接进入主代理 | 把请求交付到 Main Agent 运行入口，形成路由层与运行层边界 |

#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph UP[上游]
        GW[网关层]
    end

    subgraph CORE[路由层小模块]
        direction TB
        CR[渠道路由]
        RR[请求路由]
        MR[模型路由]
        AR[代理接入路由]
    end

    subgraph DOWN[下游]
        RUN[运行层]
    end

    GW -->|渠道上下文| CR
    CR -->|session/workspace/agent 决策| RR
    RR -->|执行路径决策| MR
    MR -->|provider/model 决策| AR
    AR -->|RunRequest| RUN
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    participant GW as 网关层
    participant CR as 渠道路由
    participant RR as 请求路由
    participant MR as 模型路由
    participant AR as 代理接入路由
    participant RUN as 运行层

    GW->>CR: 传入渠道上下文
    CR->>RR: 生成 session/workspace/agent 决策
    RR->>MR: 选择执行路径
    MR->>AR: 生成 provider/model 决策
    AR->>RUN: 下发 Main Agent RunRequest
```

### 2.4 能力层

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| SkillsManager | 加载技能并把技能暴露为统一工具能力 | `pkg/skills/` |
| Tools Registry | 统一注册和调用系统内工具 | `pkg/tools/registry.go` `pkg/tools/tools.go` |
| MCP | 接入 MCP server/client，并聚合 tools、resources、prompts | `pkg/mcp/` |
| LLM Wrapper / Providers | 统一封装模型供应商调用接口 | `pkg/llm/` `pkg/providers/` |

**用户故事**
作为用户，我希望系统能够把技能、工具、MCP 能力和模型调用统一暴露为标准能力接口，这样主代理或子代理在执行任务时可以按需调用所需能力，而不需要关心底层实现来自本地工具、外部服务还是模型提供方。

**为什么这样设计**
能力层之所以放在运行层上面，是因为运行层负责“决策”，能力层负责“供给”。如果把技能、工具、MCP、模型直接散落在运行层内部，系统会越来越难扩展，也很难支持后续插件化和外部能力接入。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 能力层整体 | 将“决策逻辑”和“能力供给”解耦，提升复用性和扩展性 | 为运行层提供统一可调用的能力接口 |
| SkillsManager | 技能是成包的能力单元，需要统一加载和管理 | 把技能转换成系统可理解、可调用的能力 |
| Tools Registry | 工具来源可能很多，需要一个统一注册表来屏蔽差异 | 提供统一的工具发现、注册和调用接口 |
| MCP | 外部能力接入不能各写一套私有协议，需要走统一标准 | 让系统接入外部 tools、resources、prompts |
| LLM Wrapper / Providers | 不同模型供应商接口不同，不能让上层感知这些差异 | 统一封装 provider/model 调用方式 |

#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph UP[上游]
        RUN[运行层]
    end

    subgraph CORE[能力层小模块]
        direction TB
        SK[SkillsManager]
        TOOL[Tools Registry]
        MCP[MCP]
        LLM[LLM Wrapper / Providers]
    end

    RUN -->|加载技能| SK
    SK -->|注册 skill 工具| TOOL
    RUN -->|统一调用工具| TOOL
    RUN -->|调用外部 MCP| MCP
    RUN -->|调用模型推理| LLM
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    participant RUN as 运行层
    participant SK as SkillsManager
    participant TOOL as Tools Registry
    participant MCP as MCP
    participant LLM as LLM Wrapper / Providers

    RUN->>SK: 加载技能
    SK->>TOOL: 注册 skill 工具
    RUN->>TOOL: 统一调用工具
    RUN->>MCP: 调用外部 MCP 能力
    RUN->>LLM: 发起模型推理
```

### 2.5 运行层（AnyClaw 核心创新点）

运行层是 AnyClaw 相比 OpenClaw 最关键的差异层。输入层、网关层和路由层主要解决“请求如何进入系统”的问题，而运行层解决的是“请求进入系统后到底由谁完成、如何完成”的问题，因此它是 AnyClaw 的核心创新点所在。

**核心创新点**
1. **Main Agent 强中心化决策**：系统不是把请求静态分发给某个执行单元，而是先统一交给 Main Agent，由它负责理解任务、拼装上下文并做最终决策。
2. **运行时内部二层逻辑路由**：一级路由只决定请求进入哪个 session、workspace 和入口路径；真正的执行路径选择，放在运行层内部由 Main Agent 完成。
3. **主代理 + 持久子代理 + 临时子代理 + 编排器的统一闭环**：PersistentSubagentRegistry、TemporarySubagentManager 和 Orchestrator 都不直接对外暴露，而是由 Main Agent 统一调度。
4. **统一汇总与统一返回**：无论任务由主代理直接完成，还是委托给子代理或多代理协作，结果最终都回流到 Main Agent 汇总，再以统一出口返回给用户。

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| Runtime Bootstrap | 按 phase 装配 config、secrets、storage、QMD、skills、tools、plugins、LLM、agent 和 orchestrator，形成完整运行容器 | `pkg/runtime/runtime.go` |
| Context Runtime / Context Loader | 管理上下文独占槽位，监听并读取 workspace bootstrap 文件，压缩历史并控制 token 窗口 | `pkg/agent/context_runtime.go` `pkg/workspace/` |
| Prompt Builder | 拼接 personality、memory、workspace files、skill prompts、tool metadata、history 等上下文，生成 system prompt | `pkg/agent/agent.go` `pkg/prompt/` |
| Capability Binding / Tool Selector | 从已注册工具与技能中筛选本轮能力，并生成 tool definitions | `pkg/agent/agent.go` `pkg/tools/` `pkg/skills/` |
| Runtime Controller | 对外提供统一运行入口，把上游请求交给运行层执行 | `pkg/runtime/runtime.go` `pkg/gateway/` |
| Main Agent | 作为强中心化统一决策点，负责主代理对话、上下文拼装、能力选择、结果生成与统一汇总 | `pkg/agent/agent.go` |
| Agent Loop | 执行 LLM 推理、Tool Call 提取、Tool 执行、结果回填和继续推理的闭环 | `pkg/agent/agent.go` |
| Orchestrator | 在复杂任务下提供多 Agent 分解、调度和协作执行能力 | `pkg/orchestrator/` |
| PersistentSubagentRegistry* | 提供持久专长子代理池，由 Main Agent 统一调度 | 差异化架构设计 |
| TemporarySubagentManager* | 提供临时子代理创建、复用和回收能力，由 Main Agent 统一调度 | 差异化架构设计 |

说明：上表前 8 项描述的是当前代码中已经清晰存在的完整运行链路；最后两项是 AnyClaw 相比 OpenClaw 的差异化调度设计，用来表达你们在运行层上的创新方向。

运行层采用 Main Agent 强中心化设计。`Runtime Controller` 只是运行时入口，负责接收上游请求并交给运行层。完整的运行层不仅包含创新性的子代理调度链路，还包括初始化装配、上下文读取、提示词拼接、能力绑定、Agent Loop 和结果回流这些基础执行环节。真正体现 AnyClaw 创新点的，是请求进入运行层后不再做简单转发，而是由 `Main Agent` 统一完成执行路径选择、子代理调度、协作编排和结果汇总。

**用户故事**
作为用户，我希望系统在接收到运行请求后，不只是简单把消息交给某个代理，而是先完成运行容器装配、上下文读取、提示词拼接和能力绑定，再由 Main Agent 决定是直接执行、调用能力还是进入多代理协作，这样我不需要手动挑选执行单元，也能获得统一、稳定且可扩展的结果返回。

**为什么这样设计**
运行层是 AnyClaw 最关键的部分，因为真正体现系统智能性的，不是“请求进来了”，而是“请求进入后谁来做、怎么做、做完怎么汇总”。AnyClaw 相比 OpenClaw 的核心差异，也正是在这里形成：不是停留在一级路由，而是在运行层内部继续做二层逻辑路由和统一执行闭环。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 运行层整体 | 把真正的智能执行过程集中到一层，形成统一决策闭环 | 决定请求如何完成、由谁完成、结果如何汇总 |
| Runtime Bootstrap | 运行前必须先把依赖装好，不能把初始化散落到执行阶段 | 装配 config、secrets、memory、skills、tools、plugins、llm 等运行依赖 |
| Context Runtime / Context Loader | 上下文过大或不完整都会导致执行质量下降 | 负责读取 bootstrap、压缩历史、控制 token 窗口 |
| Prompt Builder | 模型不能直接理解系统所有状态，需要先做结构化拼接 | 生成 system prompt，组织运行时输入 |
| Capability Binding / Tool Selector | 每轮执行可用能力不应无限开放，否则会噪声很大 | 为当前请求筛选最相关的工具和技能 |
| Runtime Controller | 运行层也需要统一入口，而不是多个执行口并存 | 承接上游请求并把它们交给运行层执行 |
| Main Agent | 需要一个统一决策中心，不然系统会变成多个执行单元互相竞争 | 负责理解任务、做决策并统一汇总结果 |
| Agent Loop | 复杂任务不可能一次模型调用就结束，需要推理-调用-观察闭环 | 执行 LLM 推理、Tool Call、结果回填和继续推理 |
| Orchestrator | 一些任务需要多 Agent 协作，不适合靠单 Agent 硬撑 | 提供任务分解、协作编排和结果编排能力 |
| PersistentSubagentRegistry* | 有些专长能力需要长期存在和复用，不能每次临时创建 | 提供稳定可复用的专长子代理池 |
| TemporarySubagentManager* | 有些复杂任务只在当前请求里需要额外执行单元 | 提供按需创建、执行和回收的临时子代理 |

#### 完整运行层关系图

```mermaid
flowchart TD
    subgraph UP[上游]
        ROUTE[路由层]
    end

    subgraph CORE[运行层完整小模块]
        BOOT[Runtime Bootstrap]
        CTRL[Runtime Controller]
        CTX[Context Runtime / Context Loader]
        PROMPT[Prompt Builder]
        SELECT[Capability Binding / Tool Selector]
        MAIN[Main Agent]
        LOOP[Agent Loop]
        ORCH[Orchestrator]
        PERSIST[PersistentSubagentRegistry*]
        TEMP[TemporarySubagentManager*]
    end

    subgraph DOWN[能力层]
        CAP[Tools / Skills / MCP / LLM / Plugins]
    end

    ROUTE -->|交付 RunRequest| BOOT
    BOOT -->|初始化 config / secrets / memory / qmd / skills / tools / plugins / llm| CTRL
    CTRL -->|读取 session / history / working dir| CTX
    CTX -->|读取 bootstrap / 压缩历史 / 控制 token| PROMPT
    PROMPT -->|拼接 system prompt| SELECT
    SELECT -->|筛选能力并生成 tool defs| MAIN
    MAIN --> LOOP
    LOOP -->|调用能力| CAP
    CAP -->|模型结果 / 工具结果| LOOP
    LOOP -->|主代理直接完成| MAIN
    LOOP -->|需要协作| ORCH
    ORCH -->|调度持久子代理| PERSIST
    ORCH -->|调度临时子代理| TEMP
    PERSIST -->|调用能力| CAP
    TEMP -->|调用能力| CAP
    PERSIST -->|结果回流| MAIN
    TEMP -->|结果回流| MAIN
    ORCH -->|编排结果| MAIN
    MAIN -->|统一汇总返回| CTRL
```

#### 完整运行层泳道图

```mermaid
sequenceDiagram
    participant ROUTE as 路由层
    participant BOOT as Runtime Bootstrap
    participant CTRL as Runtime Controller
    participant CTX as Context Runtime
    participant PROMPT as Prompt Builder
    participant SELECT as Tool Selector
    participant MAIN as Main Agent
    participant EXEC as Agent Loop
    participant CAP as 能力层
    participant ORCH as Orchestrator

    ROUTE->>BOOT: 交付 RunRequest
    BOOT->>CTRL: 完成 runtime 装配
    CTRL->>CTX: 加载 session / history / workspace
    CTX->>PROMPT: 读取 bootstrap / memory / skill prompts
    PROMPT->>SELECT: 生成 system prompt
    SELECT->>MAIN: 绑定本轮能力与 tool defs
    MAIN->>EXEC: 启动执行
    EXEC->>CAP: 调用 LLM / Tool / Skill / MCP / Plugin
    CAP-->>EXEC: 返回结果
    alt 主代理直接完成
        EXEC-->>MAIN: 生成最终结果
    else 需要多代理协作
        MAIN->>ORCH: 触发协作编排
        ORCH-->>MAIN: 返回编排结果
    end
    MAIN-->>CTRL: 汇总 RunResult
```

#### 差异化运行层关系图（AnyClaw 相比 OpenClaw 的创新部分）

说明：下图只展示运行层中“差异化调度与协作”这一部分，不代表完整运行层的全部小模块。

```mermaid
flowchart TD
    subgraph UP[上游]
        ROUTE[路由层]
    end

    subgraph CORE[运行层差异化子模块]
        BOOT[Runtime Bootstrap]
        CTRL[Runtime Controller]
        MAIN[Main Agent]
        PERSIST[PersistentSubagentRegistry*]
        TEMP[TemporarySubagentManager*]
        ORCH[Orchestrator]
    end

    subgraph DOWN[下游]
        CAP[能力层]
    end

    ROUTE -->|交付 RunRequest| BOOT
    BOOT -->|装配运行容器| CTRL
    CTRL -->|交给主代理| MAIN
    MAIN -->|主代理直接执行| CAP
    MAIN -->|选择并调度持久子代理| PERSIST
    MAIN -->|选择并调度临时子代理| TEMP
    MAIN -->|按需触发协作| ORCH
    PERSIST -->|调用能力| CAP
    PERSIST -->|结果回流| MAIN
    TEMP -->|调用能力| CAP
    TEMP -->|结果回流| MAIN
    ORCH -.辅助编排.-> PERSIST
    ORCH -.辅助编排.-> TEMP
    ORCH -.编排结果.-> MAIN
```

### 2.6 插件与扩展层

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| Plugin Registry | 加载插件清单并维护已启用插件列表 | `pkg/plugin/plugin.go` |
| Plugin Runner | 把 tool、channel、ingress 等插件能力注册到系统 | `pkg/plugin/` |
| Extension Registry | 加载扩展清单并维护扩展注册表 | `pkg/extension/extension.go` |
| 外部插件目录 | 提供本地插件接入目录 | `plugins/` |
| 外部扩展目录 | 提供渠道扩展和外部接入目录 | `extensions/` |

**用户故事**
作为开发者或管理员，我希望系统能够自动加载插件与扩展，并把它们注册到输入层或能力层中，这样我可以在不修改核心代码的前提下，为系统接入新的工具、渠道、入口或外部能力。

**为什么这样设计**
插件与扩展层的设计目标，是让系统边界可以增长，但核心代码不必频繁改动。否则每接一个渠道、工具或 workflow，都要改运行层和输入层，系统会很快失去可维护性。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 插件与扩展层整体 | 把可变能力放到核心之外，降低核心代码耦合 | 让系统支持外部能力接入和生态扩展 |
| Plugin Registry | 接入能力之前，先要有统一的发现和索引机制 | 维护插件清单和启用状态 |
| Plugin Runner | 光发现插件还不够，还要把能力真正挂到系统上 | 把插件注册为 tool、channel 或 ingress 能力 |
| Extension Registry | 外部接入不一定走插件同一条链，需要独立登记管理 | 维护渠道扩展和外部扩展注册表 |
| 外部插件目录 | 插件需要物理隔离，便于安装、卸载和管理 | 作为本地插件的落地点 |
| 外部扩展目录 | 渠道扩展和外部接入也需要独立落地点 | 作为扩展适配器与外部接入的承载目录 |

#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph SRC[接入目录]
        PLUGDIR[外部插件目录]
        EXTDIR[外部扩展目录]
    end

    subgraph CORE[插件与扩展层小模块]
        direction TB
        PREG[Plugin Registry]
        PRUN[Plugin Runner]
        EREG[Extension Registry]
    end

    subgraph TARGET[被挂载对象]
        INPUT[输入层]
        CAP[能力层]
    end

    PLUGDIR -->|加载插件清单| PREG
    PREG -->|生成插件执行器| PRUN
    PRUN -->|注册 tool 能力| CAP
    PRUN -->|注册 channel/ingress 接入| INPUT
    EXTDIR -->|加载扩展清单| EREG
    EREG -->|注册渠道扩展| INPUT
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    participant DIR as plugins/extensions
    participant PREG as Plugin Registry
    participant PRUN as Plugin Runner
    participant EREG as Extension Registry
    participant INPUT as 输入层
    participant CAP as 能力层

    DIR->>PREG: 扫描插件清单
    PREG->>PRUN: 生成插件执行器
    PRUN->>CAP: 注册 tool 能力
    PRUN->>INPUT: 注册 ingress/channel 接入
    DIR->>EREG: 扫描扩展清单
    EREG->>INPUT: 注册渠道扩展
```

### 2.7 状态与治理层（含运维）

| 小模块 | 功能 | 对应代码 |
|---|---|---|
| Config | 加载、校验、归一化配置与 profile | `pkg/config/` |
| Secrets | 管理密钥存储、激活快照和运行时解析 | `pkg/secrets/` |
| Memory | 存取长期记忆和对话记忆 | `pkg/memory/` |
| QMD | 提供结构化数据表和记录读写 | `pkg/qmd/` |
| Audit | 记录工具调用和审计事件 | `pkg/audit/` |
| Security / Policy | 提供权限、命令、路径、网络等治理规则 | `pkg/security/` `pkg/tools/policy.go` |
| Sandbox | 为工具和命令执行提供隔离边界 | `pkg/tools/sandbox.go` |
| Observability | 提供日志、指标、追踪、健康检查和 pprof | `pkg/observability/` |
| Cron Scheduler | 提供定时任务调度与持久化 | `pkg/cron/` |
| Setup / Onboard / Doctor | 提供初始化引导、provider 设置和环境诊断 | `pkg/setup/` |

**用户故事**
作为用户和管理员，我希望系统能够统一管理配置、密钥、记忆、结构化数据、审计记录、安全策略和沙箱边界，同时具备日志、健康检查、定时任务、初始化引导和诊断能力，这样系统在执行任务时既能保持上下文连续和状态可追踪，又能满足安全、可控、可运维和可审计的要求。

**为什么这样设计**
状态与治理层不能并入运行层，因为这部分承担的是“系统底座”职责。运行层关注的是任务完成，状态与治理层关注的是系统是否安全、可追踪、可恢复、可审计、可部署和可运维。两者混在一起会让执行逻辑和治理逻辑互相污染。

| 对象 | 为什么这样设计 | 作用是什么 |
|---|---|---|
| 状态与治理层整体 | 把状态管理、安全治理、审计追踪和运维保障从执行逻辑中分离 | 为整个系统提供可控、可追踪、可维护的底座能力 |
| Config | 配置必须有统一入口，否则系统行为会失控 | 加载、校验和归一化运行配置 |
| Secrets | 敏感信息不能和普通配置混放 | 管理密钥存储、激活和运行时解析 |
| Memory | 系统需要跨轮次保留上下文，不能只靠当前消息 | 提供长期记忆和对话记忆能力 |
| QMD | 纯文本记忆不适合结构化状态读写 | 提供结构化数据表与记录管理能力 |
| Audit | 高风险系统必须能回溯发生过什么 | 记录工具调用和审计事件 |
| Security / Policy | 权限和规则不能靠各个工具各自判断 | 统一定义权限、命令、路径和网络策略 |
| Sandbox | 有些执行必须与宿主环境隔离 | 为工具和命令执行提供隔离边界 |
| Observability | 没有可观测性，就无法知道系统是否健康 | 提供日志、指标、追踪和健康检查能力 |
| Cron Scheduler | 有些任务不是用户实时触发，而是周期执行 | 提供定时任务调度和状态持久化 |
| Setup / Onboard / Doctor | 系统首次使用和环境诊断不能靠人工记忆 | 提供初始化引导、环境检查和问题诊断能力 |

#### 小模块运行关系图

```mermaid
flowchart LR
    subgraph CALLER[调用方]
        CORE[其他各层]
    end

    subgraph STATE[状态与治理层小模块]
        direction TB
        CFG[Config]
        SEC[Secrets]
        MEM[Memory]
        QMD[QMD]
        GOV[Security / Policy]
        SBX[Sandbox]
        AUD[Audit]
        OBS[Observability]
        CRON[Cron Scheduler]
        SETUP[Setup / Onboard / Doctor]
    end

    CORE -->|读取配置| CFG
    CFG -->|解析密钥引用| SEC
    CORE -->|读写记忆| MEM
    CORE -->|读写结构化数据| QMD
    CORE -->|校验治理规则| GOV
    GOV -->|施加隔离边界| SBX
    CORE -->|写入审计| AUD
    CORE -->|采集日志与指标| OBS
    OBS -->|暴露健康检查| CORE
    CRON -->|触发周期任务| CORE
    SETUP -->|执行初始化与诊断| CORE
```

#### 小模块泳道图

```mermaid
sequenceDiagram
    participant CORE as 其他各层
    participant CFG as Config
    participant SEC as Secrets
    participant MEM as Memory
    participant QMD as QMD
    participant GOV as Security / Policy
    participant SBX as Sandbox
    participant AUD as Audit
    participant OBS as Observability
    participant CRON as Cron Scheduler
    participant SETUP as Setup / Onboard / Doctor

    CORE->>CFG: 读取配置
    CFG->>SEC: 解析密钥引用
    CORE->>MEM: 读写记忆
    CORE->>QMD: 读写结构化数据
    CORE->>GOV: 校验治理规则
    GOV->>SBX: 施加隔离边界
    CORE->>AUD: 写入审计记录
    CORE->>OBS: 采集日志与指标
    CRON->>CORE: 触发周期任务
    SETUP->>CORE: 初始化与环境诊断
```



## 3. 子模块详解

## 3.1 输入层

### 1）CLI 入口

**为什么这样设计**
CLI 入口被单独保留，是因为它是系统最直接、最低依赖的使用方式。对于开发调试、本地执行、问题定位和演示场景，CLI 都能提供最快的反馈回路，因此不适合被完全隐藏到其他入口之后。

**1. 模块作用与用途**
CLI 入口负责接收本地命令、交互式输入和启动参数，是用户在终端环境下使用 AnyClaw 的主要入口。它既可以直接驱动本地运行时，也可以作为 Gateway 客户端接入远程网关。

**2. 模块规格**

```
type RuntimeState struct {
    // 网关客户端、本地 agent/controller、配置、工作目录、sessionID 等运行态字段
}

func runInteractive(ctx context.Context, state *RuntimeState)
func runGatewayClientInteractive(ctx context.Context, state *RuntimeState)
func runStateTask(ctx context.Context, state *RuntimeState, input string) (string, error)
func runRootCommandGatewayFirst(ctx context.Context, args []string) error

```

**3. 模块详解**
CLI 会根据启动方式进入不同分支，例如本地交互模式、任务模式、Gateway 模式或管理命令模式。在本地模式下，它可直接调用运行时控制入口；在远程模式下，它会通过 Gateway Client 把请求发往网关层。CLI 的设计目标是把用户输入尽量早地收敛为统一请求形式，避免后续模块感知终端细节。



### 2）渠道适配器

**1. 模块作用与用途**
渠道适配器负责对接 Telegram、Slack、Discord、WhatsApp、Signal 等外部消息来源，把各平台的原始协议转换为系统可理解的统一消息形式。

**2. 模块规格**

```
type Adapter interface {
    Name() string
    Enabled() bool
    Run(ctx context.Context, handle InboundHandler) error
    Status() Status
}

type StreamAdapter interface {
    Adapter
    RunStream(ctx context.Context, handle StreamChunkHandler) error
}

type TelegramAdapter struct{}
type SlackAdapter struct{}
type DiscordAdapter struct{}
type WhatsAppAdapter struct{}
type SignalAdapter struct{}

func (a *TelegramAdapter) Run(ctx context.Context, runMessage InboundHandler) error
func (a *SlackAdapter) Run(ctx context.Context, handle InboundHandler) error
func (a *DiscordAdapter) Run(ctx context.Context, handle InboundHandler) error
func (a *WhatsAppAdapter) HandleInbound(ctx context.Context, source string, text string, messageID string, profileName string, handle InboundHandler) (string, string, error)
func (a *SignalAdapter) Run(ctx context.Context, handle InboundHandler) error

```

**3. 模块详解**
每个渠道适配器负责维护与对应平台的通信细节，例如轮询、Webhook、消息 ID、线程信息和用户标识。适配器不直接承担核心业务逻辑，而是把不同平台的差异“翻译”为统一输入对象后交给后续模块处理。这样系统在增加新渠道时，只需扩展新的适配器实现。



### 3）渠道抽象与管理

**1. 模块作用与用途**
渠道抽象与管理模块负责屏蔽不同渠道之间的实现差异，并统一组织各类适配器的生命周期、状态与回调方式。

**2. 模块规格**

```
type InboundHandler func(ctx context.Context, sessionID string, message string, meta map[string]string) (string, string, error)
type StreamChunkHandler func(ctx context.Context, sessionID string, message string, meta map[string]string, onChunk func(chunk string) error) (string, error)

type Status struct {
    Name         string
    Enabled      bool
    Running      bool
    Healthy      bool
    LastError    string
    LastActivity time.Time
}

type BaseAdapter struct {
    // status 状态封装
}

type Manager struct {
    // adapters []Adapter
}

func NewBaseAdapter(name string, enabled bool) BaseAdapter
func NewManager(adapters ...Adapter) *Manager
func (m *Manager) Run(ctx context.Context, handle InboundHandler)
func (m *Manager) Statuses() []Status

```

**3. 模块详解**
该模块定义统一的 Adapter、Manager、RouteRequest、RouteDecision 等抽象，使 Gateway 不需要知道某条消息来自哪个具体平台。它的重点不是处理业务，而是建立一致的“渠道接入契约”，使输入层具备统一接入与统一调度能力。



### 4）输入标准化

**1. 模块作用与用途**
输入标准化模块负责把用户命令、渠道消息、线程上下文和来源元信息统一整理为后续可路由、可执行的标准请求对象。

**2. 模块规格**

```
type RouteRequest struct {
    Channel  string
    Source   string
    Text     string
    ThreadID string
    IsGroup  bool
    GroupID  string
}

type RouteDecision struct {
    Key         string
    SessionMode string
    SessionID   string
    QueueMode   string
    ReplyBack   bool
    Title       string
    MatchedRule string
    Agent       string
    Org         string
    Project     string
    Workspace   string
    IsThread    bool
    ThreadID    string
}

```

------

**3. 模块详解**
这是输入层向网关层交付的最后一步。经过标准化后，请求将不再保留过多来源耦合信息，而是以统一格式进入网关层。该模块的价值在于让后续网关、路由和运行时都面向统一请求结构，而不是面向某个具体平台协议



## 3.2 网关层

### 1）Gateway Server

**1. 模块作用与用途**
Gateway Server 是系统对外的统一接入核心，负责提供 HTTP、WebSocket、Webhook 和控制面相关服务。

**2. 模块规格**

```
type Server struct {
    // app, store, sessions, runtimePool, tasks, chatModule, approvals, plugins 等
}

type Status struct {
    OK         bool
    Status     string
    Version    string
    Provider   string
    Model      string
    Address    string
    WorkingDir string
    WorkDir    string
    Sessions   int
    Events     int
    Skills     int
    Tools      int
    Secured    bool
    Users      int
}

func New(app *runtime.App) (*Server, error)
func (s *Server) Run(ctx context.Context) error

```

**3. 模块详解**
Gateway Server 负责把外部请求引入系统内部控制流程，并将其分发给 SessionManager、TaskManager、RuntimePool 等子模块。它本身不承担具体推理，而是承担入口控制、请求编排、状态回写和外围治理协调的职责，是系统的控制面中心



### 2）Store

**1. 模块作用与用途**
Store 负责持久化保存 session、task、approval、event、tool activity、audit 等网关层状态。

**2. 模块规格**

```
type Session struct {
    ID            string
    Title         string
    Agent         string
    Org           string
    Project       string
    Workspace     string
    History       []prompt.Message
    Messages      []SessionMessage
    SessionMode   string
    QueueMode     string
    Presence      string
    Typing        bool
}

type Event struct {
    ID        string
    Type      string
    SessionID string
    Timestamp time.Time
    Payload   map[string]any
}

type Task struct {
    ID             string
    Title          string
    Input          string
    Status         string
    Assistant      string
    SessionID      string
    PlanSummary    string
    ExecutionState *TaskExecutionState
}

type Approval struct {
    // task/session/tool/action/status/payload/signature 等审批字段
}

type Store struct {
    // sessions, tasks, approvals, events, tools, audit, orgs/projects/workspaces 等
}

func NewStore(baseDir string) (*Store, error)
func (s *Store) SaveSession(session *Session) error
func (s *Store) GetSession(id string) (*Session, bool)
func (s *Store) ListSessions() []*Session
func (s *Store) AppendTask(task *Task) error
func (s *Store) UpdateTask(task *Task) error
func (s *Store) GetTask(id string) (*Task, bool)
func (s *Store) AppendApproval(approval *Approval) error
func (s *Store) UpdateApproval(approval *Approval) error
func (s *Store) AppendEvent(event *Event) error
func (s *Store) AppendToolActivity(activity *ToolActivityRecord) error

```

**3. 模块详解**
Store 为网关层提供统一状态底座。SessionManager、TaskManager、审批模块和控制面接口都依赖它完成读写。其价值在于让系统具备跨请求、跨会话和跨重启的状态连续性，并为运维和审计提供查询基础。



### 3）SessionManager

**1. 模块作用与用途**
SessionManager 负责管理会话生命周期、消息历史、用户映射、presence 状态和会话元信息。

**2. 模块规格**

```
type SessionAgent interface {
    GetHistory() []prompt.Message
    SetHistory([]prompt.Message)
}

type SessionManager struct {
    // store, agent 等
}

type SessionCreateOptions struct {
    Title         string
    AgentName     string
    Org           string
    Project       string
    Workspace     string
    SessionMode   string
    QueueMode     string
    ReplyBack     bool
    SourceChannel string
    SourceID      string
}

type SessionPatchOptions struct {
    Title       string
    Agent       string
    Org         string
    Project     string
    Workspace   string
    ReplyBack   *bool
    SessionMode string
    QueueMode   string
}

func NewSessionManager(store *Store, agent SessionAgent) *SessionManager
func (m *SessionManager) Create(title string, agentName string, org string, project string, workspace string) (*Session, error)
func (m *SessionManager) CreateWithOptions(opts SessionCreateOptions) (*Session, error)
func (m *SessionManager) Get(id string) (*Session, bool)
func (m *SessionManager) AddExchange(sessionID string, userText string, assistantText string) (*Session, error)
func (m *SessionManager) SetUserMapping(sessionID string, userID string, userName string, replyTarget string, threadID string, transportMeta map[string]string) (*Session, error)
func (m *SessionManager) SetPresence(sessionID string, presence string, typing bool) (*Session, error)
func (m *SessionManager) EnqueueTurn(sessionID string) (*Session, error)
func (m *SessionManager) PatchSession(sessionID string, opts SessionPatchOptions) (*Session, error)
func (m *SessionManager) Abort(sessionID string) (*Session, error)

```

**3. 模块详解**
该模块是网关层里最核心的“上下文承载器”。它决定某次请求属于哪个 session，以及该 session 当前绑定哪个 agent、哪个 workspace 和什么历史上下文。很多上层逻辑看似在“处理消息”，实际上本质上都是在操作和推进 session 状态。



### 4）TaskManager

**1. 模块作用与用途**
TaskManager 负责任务创建、计划生成、步骤推进、审批等待、恢复点维护和结果汇总。

**2. 模块规格**

```
type TaskManager struct {
    // store, sessions, runtimePool, planner, approvals, router, registry 等
}

type TaskCreateOptions struct {
    Title     string
    Input     string
    Assistant string
    Org       string
    Project   string
    Workspace string
    SessionID string
}

type TaskExecutionResult struct {
    Task           *Task
    Session        *Session
    ToolActivities []agent.ToolActivity
}

func NewTaskManager(store *Store, sessions *SessionManager, runtimePool *RuntimePool, app taskAppInfo, planner taskPlanner, approvals *approvalManager, router *routing.Router, registry *plugin.Registry) *TaskManager
func (m *TaskManager) Create(opts TaskCreateOptions) (*Task, error)
func (m *TaskManager) List() []*Task
func (m *TaskManager) Get(id string) (*Task, bool)
func (m *TaskManager) Steps(taskID string) []*TaskStep
func (m *TaskManager) MarkRejected(taskID string, stepIndex int, reason string) error
func (m *TaskManager) Execute(ctx context.Context, taskID string) (*TaskExecutionResult, error)

```

**3. 模块详解**
TaskManager 主要服务于“任务型请求”，而不是普通对话请求。它会先构造计划，再结合请求路由结果建立较低成本的执行路径，必要时再进入 planner 或人工审批环节。它是网关层中最接近“应用执行编排”的模块。



### 5）RuntimePool

**1. 模块作用与用途**
RuntimePool 负责按 agent / org / project / workspace 复用或创建运行时实例，降低重复初始化成本。

**2. 模块规格**

```
type RuntimeInfo struct {
    Key           string
    Agent         string
    Org           string
    Project       string
    Workspace     string
    WorkspacePath string
    WorkDir       string
    CreatedAt     time.Time
    LastUsedAt    time.Time
    SessionCount  int
    Hits          int
    Builds        int
    LastReason    string
}

type RuntimeMetrics struct {
    Hits      int
    Builds    int
    Evictions int
    Refreshes int
}

type RuntimePool struct {
    // configPath, store, runtimes, maxInstances, idleTTL, metrics
}

func NewRuntimePool(configPath string, store *Store, maxInstances int, idleTTL time.Duration) *RuntimePool
func (p *RuntimePool) GetOrCreate(agentName string, org string, project string, workspaceID string) (*appRuntime.App, error)
func (p *RuntimePool) List() []RuntimeInfo
func (p *RuntimePool) Refresh(agentName string, org string, project string, workspaceID string)
func (p *RuntimePool) Metrics() RuntimeMetrics
func (p *RuntimePool) Status() PoolStatus
func (p *RuntimePool) Invalidate(agentName string, org string, project string, workspaceID string)
func (p *RuntimePool) InvalidateAll()

```

**3. 模块详解**
RuntimePool 的价值是把“运行时容器”从一次性对象变成可缓存复用资源。这样相同工作空间和代理配置的请求可以命中已有 runtime，减少重复启动 LLM、工具、记忆和技能装配带来的开销。它是网关层与运行层之间的重要桥梁。



### 6）Approval / Auth / RateLimit

**1. 模块作用与用途**
该组模块提供鉴权、权限控制、危险操作审批和请求限流能力，是网关层的基础治理机制。

**2. 模块规格**

```
type approvalManager struct {
    // store, nextID, nowFunc
}

func (m *approvalManager) Request(taskID string, sessionID string, stepIndex int, toolName string, action string, payload map[string]any) (*Approval, error)
func (m *approvalManager) Resolve(id string, approved bool, actor string, comment string) (*Approval, error)

type AuthUser struct {
    Name                string
    Role                string
    Permissions         []string
    PermissionOverrides []string
    Scopes              []string
    Orgs                []string
    Projects            []string
    Workspaces          []string
}

type authMiddleware struct {
    cfg *config.SecurityConfig
}

func (m *authMiddleware) Wrap(path string, next http.HandlerFunc) http.HandlerFunc
func UserFromContext(ctx context.Context) *AuthUser
func HasPermission(user *AuthUser, permission string) bool
func HasScope(user *AuthUser, workspace string) bool
func HasHierarchyAccess(user *AuthUser, org string, project string, workspace string) bool

type RateLimiter struct {
    // requests, maxReqs, windowSec
}

func NewRateLimiter(maxReqs int, windowSec int) *RateLimiter
func (r *RateLimiter) Wrap(next http.HandlerFunc) http.HandlerFunc

```

------

**3. 模块详解**
这部分模块不负责业务执行，而负责决定“是否允许执行”。认证与限流控制入口请求边界，审批机制则深入到 session 和 task 运行过程中，对高风险工具调用进行拦截和恢复。它保证 Gateway 作为统一入口时具备可控和安全的行为边界。



## 3.3 路由层

### 1）渠道路由

**1. 模块作用与用途**
渠道路由负责根据渠道来源、线程信息、会话模式和预设规则，确定渠道消息应进入哪个 session 和工作空间。

**2. 模块规格**

```
type RouteRequest struct {
    Channel  string
    Source   string
    Text     string
    ThreadID string
    IsGroup  bool
    GroupID  string
}

type RouteDecision struct {
    Key         string
    SessionMode string
    SessionID   string
    QueueMode   string
    ReplyBack   bool
    Title       string
    MatchedRule string
    Agent       string
    Org         string
    Project     string
    Workspace   string
    IsThread    bool
    ThreadID    string
}

type Router struct {
    config config.RoutingConfig
}

func NewRouter(cfg config.RoutingConfig) *Router
func (r *Router) Decide(req RouteRequest) RouteDecision

```

**3. 模块详解**
渠道路由解决的是“消息归属”问题，而不是“任务怎么做”问题。它会根据配置中的默认模式和规则生成路由决策，决定消息进入 shared、per-chat 还是 per-message 类型会话，并可附带 agent、workspace、queue mode 等信息。它是渠道消息进入业务执行前的第一道上下文决策环节。



### 2）请求路由

**1. 模块作用与用途**
请求路由负责根据请求内容选择合适的执行路径，例如规则直达、工作流匹配、轻量分类、模板匹配或 planner 兜底。

**2. 模块规格**

```
type PlannerClient interface {
    Chat(ctx context.Context, messages []llm.Message, tools []llm.ToolDefinition) (*llm.Response, error)
    Name() string
}

type Router struct {
    // registry, config, llmClient, planner, nowFunc, cache
}

type TaskIntent struct {
    ID           string
    Title        string
    Input        string
    RawInput     string
    UserID       string
    Workspace    string
    Org          string
    Project      string
    SessionID    string
    CreatedAt    time.Time
    RiskLabels   []string
    PrivacyScope string
    DataScope    string
}

type RouteResult struct {
    Mode             string
    Plugin           string
    Workflow         string
    App              string
    Confidence       float64
    RequiresApproval bool
    RiskLevel        string
    TokenCost        int
    Explanation      string
    WorkflowMatch    *plugin.AppWorkflowMatch
}

func NewRouter(registry *plugin.Registry, config *config.Config, llmClient llm.Client, planner PlannerClient) *Router
func (r *Router) RouteTask(ctx context.Context, intent TaskIntent) (*RouteResult, error)
func (r *Router) ResolveWorkflowMatches(ctx context.Context, input string, limit int) []plugin.AppWorkflowMatch
func (r *Router) ResolveWorkflowMatchesWithPairings(ctx context.Context, input string, limit int, pairings []any) []plugin.AppWorkflowMatch
func (r *Router) RerankWorkflowMatches(ctx context.Context, input string, candidates []plugin.AppWorkflowMatch) ([]plugin.AppWorkflowMatch, bool)
func (r *Router) BuildCapabilityGraph() *CapabilityGraph
func (r *Router) ClearCache()

```

**3. 模块详解**
请求路由的目标是在尽可能低成本的前提下，把任务映射到最合适的能力路径。它内部采用分层策略：先查缓存，再规则匹配，再工作流检索，再轻量分类和模板匹配，最后才回退到 planner。它的核心价值是减少无谓的大模型规划，提高常见任务的响应效率和可控性。



### 3）模型路由

**1. 模块作用与用途**
模型路由负责根据请求内容和 LLM 路由配置，为当前请求选择更合适的 provider/model 组合。

**2. 模块规格**

```
type Decision struct {
    Provider string
    Model    string
    Reason   string
}

func DecideLLM(cfg config.LLMConfig, input string) Decision

```

**3. 模块详解**
模型路由解决的是“当前请求该用哪类模型”问题，而不是“当前请求该交给谁执行”。根据当前代码，它会先读取默认 provider/model，再依据 `LLM.Routing` 配置中的关键词命中结果，在 fast 与 reasoning 路径之间做切换。这样系统可以把普通请求优先交给更轻量、更便宜的模型，把复杂请求交给更强推理模型，从而平衡速度、成本与效果。



### 4）代理接入路由

**1. 模块作用与用途**
代理接入路由负责把已经完成会话和请求决策的请求交付到正确的 Main Agent 会话入口，并将其纳入后续代理执行链。

**2. 模块规格**

```
type RuntimePool struct {
    // configPath, store, runtimes, maxInstances, idleTTL, metrics
}

type App struct {
    Agent        *agent.Agent
    Orchestrator *orchestrator.Orchestrator
    WorkDir      string
    WorkingDir   string
}

func (p *RuntimePool) GetOrCreate(agentName string, org string, project string, workspaceID string) (*appRuntime.App, error)
func (a *Agent) Run(ctx context.Context, userInput string) (string, error)
func (a *Agent) RunStream(ctx context.Context, userInput string, onChunk func(string)) error

```

**3. 模块详解**
这部分更像路由层与运行层之间的交接面。它会根据前面已经确定好的 agent、org、project、workspace 等路由结果，先通过 `RuntimePool.GetOrCreate` 命中或创建目标运行时，再把请求交给 `Agent.Run` 或 `Agent.RunStream`。因此，代理接入路由的职责是“把请求送到正确的 Main Agent 入口”，而不是在这里决定所有子代理协作细节。



## 3.4 能力层

### 1）SkillsManager

**1. 模块作用与用途**
SkillsManager 负责加载技能并把技能暴露为统一可调用能力。

**2. 模块规格**

```
type Skill struct {
    Name           string
    Description    string
    Version        string
    Commands       []Command
    Prompts        map[string]string
    Tools          []Tool
    Metadata       map[string]string
    Permissions    []string
    Entrypoint     string
    Source         string
    Registry       string
    Homepage       string
    InstallCommand string
}

type SkillsManager struct {
    // dir, skills
}

type ExecutionOptions struct {
    AllowExec          bool
    ExecTimeoutSeconds int
}

func NewSkillsManager(dir string) *SkillsManager
func (s *SkillsManager) Load() error
func (s *SkillsManager) Get(name string) (*Skill, bool)
func (s *SkillsManager) List() []*Skill
func (s *SkillsManager) RegisterTools(registry *tools.Registry, opts ExecutionOptions)
func (s *SkillsManager) FilterEnabled(names []string) *SkillsManager
func (s *SkillsManager) Execute(ctx context.Context, name string, input map[string]any, opts ExecutionOptions) (string, error)
func (s *SkillsManager) GetSystemPrompts() []string

```

**3. 模块详解**
SkillsManager 让系统具备“按包接入能力”的机制。技能既可以提供知识补充，也可以注册成工具参与执行，因而它是能力层中连接文本说明、流程约束与可执行能力的重要模块。



### 2）Tools Registry

**1. 模块作用与用途**
Tools Registry 负责统一注册、发现和调用系统内工具，是代理与能力之间的标准接口层。

**2. 模块规格**

```
type ToolFunc func(ctx context.Context, input map[string]any) (string, error)

type Tool struct {
    Name        string
    Description string
    InputSchema map[string]any
    Handler     ToolFunc
    Category    ToolCategory
    AccessLevel ToolAccessLevel
    Timeout     time.Duration
    Retryable   bool
    MaxRetries  int
}

type Registry struct {
    // tools, categories, cache, cacheTTL
}

func NewRegistry() *Registry
func (r *Registry) RegisterTool(name string, desc string, schema map[string]any, handler ToolFunc)
func (r *Registry) Register(t *Tool)
func (r *Registry) Get(name string) (*Tool, bool)
func (r *Registry) ListTools() []*Tool
func (r *Registry) Call(ctx context.Context, name string, input map[string]any) (string, error)
func (r *Registry) CallWithRetry(ctx context.Context, name string, input map[string]any, maxRetries int) (string, error)
func (r *Registry) GetToolDefinitionsJSON() (string, error)
func (r *Registry) List() []ToolInfo

```

**3. 模块详解**
无论工具来自内置实现、技能扩展还是插件，最终都会注册到统一工具表中。代理执行时只面向统一工具接口，而不直接感知具体工具来源。这种设计使能力层保持良好的扩展性和一致性。



### 3）MCP

**1. 模块作用与用途**
MCP 模块负责接入 MCP server/client，并聚合 tools、resources 和 prompts 等外部能力。

**2. 模块规格**

```
type Client struct {
    // name, command, args, env, conn/process/tools/resources/prompts
}

type Tool struct {
    Name        string
    Description string
    InputSchema map[string]any
}

type Resource struct {
    URI         string
    Name        string
    Description string
}

func NewClient(name, command string, args []string, env map[string]string) *Client
func (c *Client) Connect(ctx context.Context) error
func (c *Client) CallTool(ctx context.Context, name string, args map[string]any) (any, error)
func (c *Client) ReadResource(ctx context.Context, uri string) (any, error)
func (c *Client) GetPrompt(ctx context.Context, name string, args map[string]string) (any, error)
func (c *Client) ListTools() []Tool
func (c *Client) Close() error

type Server struct {
    // name, version, tools, resources, prompts
}

func NewServer(name, version string) *Server
func (s *Server) RegisterTool(tool ServerTool)
func (s *Server) RegisterResource(res ServerResource)
func (s *Server) RegisterPrompt(prompt ServerPrompt)
func (s *Server) ListTools() []ServerTool
func (s *Server) Run(ctx context.Context) error

```

**3. 模块详解**
MCP 使系统可以将外部工具和上下文能力纳入统一执行体系。它不局限于“调用工具”，还可以接入资源、提示和结构化上下文，从而扩展代理可使用的信息与能力边界。



### 4）LLM Wrapper / Providers

**1. 模块作用与用途**
LLM Wrapper / Providers 负责统一封装模型提供方调用接口，为系统提供一致的大模型访问方式。

**2. 模块规格**

```
type Config struct {
    Provider    string
    Model       string
    APIKey      string
    BaseURL     string
    Temperature float64
}

type Client interface {
    Name() string
    Chat(ctx context.Context, messages []Message, tools []ToolDefinition) (*Response, error)
    StreamChat(ctx context.Context, messages []Message, tools []ToolDefinition, onChunk func(string)) error
}

type Message struct { /* Role, Content 等 */ }
type Response struct { /* Content, ToolCalls, Usage 等 */ }
type ToolDefinition struct { /* Name, Description, Parameters 等 */ }

type ClientWrapper struct {
    // cfg, client
}

func NewClient(cfg Config) (Client, error)
func NewClientWrapper(cfg Config) (*ClientWrapper, error)
func (w *ClientWrapper) Chat(ctx context.Context, messages []Message, tools []ToolDefinition) (*Response, error)
func (w *ClientWrapper) StreamChat(ctx context.Context, messages []Message, tools []ToolDefinition, onChunk func(string)) error
func (w *ClientWrapper) SwitchProvider(provider string) error
func (w *ClientWrapper) SwitchModel(model string) error
func (w *ClientWrapper) SetAPIKey(apiKey string) error

```

------

**3. 模块详解**
该模块屏蔽不同大模型服务商之间的 API 差异，使上层代理与工具逻辑不需要针对单一供应商编写特殊逻辑。模型路由最终选择的 provider/model，也由这一层落实执行。



## 3.5 运行层

说明：本节在原有运行层描述基础上，补充当前代码中已经明确存在的上下文读取、提示词拼接、能力绑定和 Agent Loop 等基础执行模块。同时，持久/临时子代理部分保留为 AnyClaw 的差异化架构表达。

### 1）Runtime Bootstrap

**1. 模块作用与用途**
Runtime Bootstrap 负责装配配置、密钥、存储、QMD、技能、工具、插件、LLM、Agent 与 Orchestrator 等运行时依赖，形成完整可执行的运行容器。

**2. 模块规格**

```
type BootEvent struct {
    Phase   BootPhase
    Status  string
    Message string
    Err     error
    Dur     time.Duration
}

type BootstrapOptions struct {
    ConfigPath         string
    Config             *config.Config
    Progress           BootProgress
    WorkingDirOverride string
}

type App struct {
    ConfigPath         string
    Config             *config.Config
    Agent              *agent.Agent
    LLM                *llm.ClientWrapper
    Memory             memory.MemoryBackend
    Skills             *skills.SkillsManager
    Tools              *tools.Registry
    Plugins            *plugin.Registry
    Audit              *audit.Logger
    Orchestrator       *orchestrator.Orchestrator
    QMD                *qmd.Client
    SecretsManager     *secrets.ActivationManager
    SecretsStore       *secrets.Store
    WorkDir            string
    WorkingDir         string
}

func Bootstrap(opts BootstrapOptions) (*App, error)
func NewApp(configPath string) (*App, error)
func NewAppFromConfig(configPath string, cfg *config.Config) (*App, error)
func NewTargetApp(configPath string, agentName string, workingDir string) (*App, error)

```

**3. 模块详解**
它是运行层的装配工厂，决定系统启动时到底会具备哪些能力和资源。根据当前代码，Bootstrap 不是简单初始化一个 Agent，而是按 phase 依次完成：

1. Config / Secrets 初始化
2. Storage / Memory / Workspace 初始化
3. QMD 初始化
4. Skills 加载
5. Tools 注册
6. Plugins 装配
7. LLM Client 初始化
8. Main Agent 创建
9. Orchestrator 初始化

因此，Bootstrap 是运行层完整链路的入口，而不是只有“拉起容器”这么简单。

### 2）Context Runtime / Context Loader

**1. 模块作用与用途**
Context Runtime / Context Loader 负责读取和维护运行时上下文，包括 workspace bootstrap 文件、对话历史、context slot、历史压缩和 token 窗口控制。

**2. 模块规格**

```
type contextRuntime struct {
    slot          *ctxengine.ExclusiveSlot
    estimator     ctxengine.TokenEstimator
    maxTokens     int
    safetyMargin  int
    contextEngine ctxpkg.ContextEngine
}

func (r *contextRuntime) loadBootstrapFiles(workingDir string) ([]workspace.BootstrapFile, error)
func (r *contextRuntime) compactHistory(ctx context.Context, history []prompt.Message, llmCaller LLMCaller) ([]prompt.Message, error)
func (r *contextRuntime) enforceTokenLimit(systemPrompt string, history []prompt.Message) ([]prompt.Message, error)
func (r *contextRuntime) acquire(ctx context.Context, owner string) (*contextExecution, error)
func (r *contextRuntime) release(exec *contextExecution)

```

**3. 模块详解**
这一模块对应的是运行层里最容易被忽略、但实际非常关键的部分。它负责让 Main Agent 在真正执行前先拿到“够用且不过载”的上下文：一方面从 workspace 中读取 BOOTSTRAP、IDENTITY、MEMORY 等文件，另一方面压缩历史消息并控制 token 上限，避免提示词和历史上下文失控。



### 3）Prompt Builder

**1. 模块作用与用途**
Prompt Builder 负责把 personality、memory、workspace 文件、技能提示词和历史对话拼接成真正可供模型消费的系统提示与消息列表。

**2. 模块规格**

```
func (a *Agent) prepareSystemPrompt(ctx context.Context, selectedTools []tools.ToolInfo) (string, error)
func (a *Agent) buildSystemPromptForToolInfos(toolList []tools.ToolInfo) (string, error)
func (a *Agent) buildPromptMemory() string
func (a *Agent) buildMessages(systemPrompt string) []llm.Message

```

**3. 模块详解**
这一模块决定了 Main Agent 最终“看到什么”。它不是简单把历史消息原样交给模型，而是把记忆、workspace bootstrap、技能系统提示和工具说明统一拼接成结构化输入，因此它是运行层里把状态转换成推理输入的关键环节。



### 4）Capability Binding / Tool Selector

**1. 模块作用与用途**
Capability Binding / Tool Selector 负责根据当前用户输入，从已注册工具和技能中筛出本轮真正可用的能力，并生成对应的 tool definitions。

**2. 模块规格**

```
func (a *Agent) selectToolInfos(userInput string) []tools.ToolInfo
func buildToolDefinitionsFromInfos(toolList []tools.ToolInfo) []llm.ToolDefinition

```

**3. 模块详解**
它的价值在于避免“所有能力永远全量暴露”带来的噪声和风险。系统会先结合当前输入筛选出更相关的工具与技能，再把这些能力绑定到本轮执行上下文中，从而提升工具调用质量，也降低无关能力干扰主代理决策的概率。



### 5）Runtime Controller

**1. 模块作用与用途**
Runtime Controller 对外提供统一运行入口，负责接收上游执行请求并将其转接到主代理运行链。

**2. 模块规格**

```
type App struct {
    Agent        *agent.Agent
    Orchestrator *orchestrator.Orchestrator
    WorkDir      string
    WorkingDir   string
}

func Bootstrap(opts BootstrapOptions) (*App, error)
func NewApp(configPath string) (*App, error)
func NewTargetApp(configPath string, agentName string, workingDir string) (*App, error)

```

**3. 模块详解**
它的职责是把网关层交付的执行请求转接到运行层内部，而不是自己承担复杂推理。按照当前代码实现，`Runtime Controller` 并不是一个单独文件里的独立控制器，而更接近由 `runtime.App` 承载的运行时入口容器，再由网关把请求挂接到 `Agent.Run` / `Agent.RunStream` 等执行入口上。真正的统一决策中心仍然是 Main Agent。



### 6）Main Agent

**1. 模块作用与用途**
Main Agent 是运行层的统一决策中心，负责主代理对话、上下文装配结果接收、能力调用决策、结果生成和统一汇总。

**2. 模块规格**

```
type Config struct {
    Name             string
    Description      string
    Personality      string
    LLM              LLMCaller
    Memory           memory.MemoryBackend
    Skills           *skills.SkillsManager
    Tools            *tools.Registry
    WorkDir          string
    WorkingDir       string
    MaxContextTokens int
}

type Agent struct {
    // cfg/history/observer/approval hooks 等
}

func New(cfg Config) *Agent
func (a *Agent) Run(ctx context.Context, userInput string) (string, error)
func (a *Agent) RunStream(ctx context.Context, userInput string, onChunk func(string)) error
func (a *Agent) GetHistory() []prompt.Message
func (a *Agent) SetHistory(history []prompt.Message)
func (a *Agent) GetLastToolActivities() []ToolActivity

```

**3. 模块详解**
在强中心化设计下，Main Agent 不只是对话执行者，更是整个运行层的统一控制点。请求进入运行层后，最终由它决定是直接回答、调用工具、触发协作，还是进一步委托子代理执行，因此它是 AnyClaw 与普通“单轮模型调用器”之间最重要的区别之一。



### 7）Agent Loop

**1. 模块作用与用途**
Agent Loop 负责执行主代理内部的推理闭环，包括调用 LLM、提取 Tool Call、执行工具、回填结果和继续推理，直到得到最终输出。

**2. 模块规格**

```
type LLMCaller interface {
    Chat(ctx context.Context, messages []llm.Message, tools []llm.ToolDefinition) (*llm.Response, error)
    StreamChat(ctx context.Context, messages []llm.Message, tools []llm.ToolDefinition, onChunk func(string)) error
    Name() string
}

func (a *Agent) chatWithTools(ctx context.Context, messages []llm.Message, toolDefs []llm.ToolDefinition) (string, error)
func (a *Agent) extractToolCalls(resp *llm.Response) []ToolCall

```

**3. 模块详解**
运行层真正的“执行味道”体现在这里。它不是一次模型调用就结束，而是进入一个推理-调用-观察-继续推理的闭环：先问模型，再执行工具，再把工具结果喂回模型，直到没有新的工具调用需求或达到结束条件。也正是在这一层，系统才具备完成复杂任务的连续执行能力。



### 8）Orchestrator

**1. 模块作用与用途**
Orchestrator 在需要时提供多代理协作编排能力，用于组织多个代理之间的协作关系。

**2. 模块规格**

```
type OrchestratorConfig struct {
    WorkDir       string
    WorkingDir    string
    MaxAgents     int
    SessionTTL    time.Duration
    AllowParallel bool
}

type Orchestrator struct {
    // cfg, llmClient, skills, tools, memory, planner 等
}

type OrchestratorResult struct {
    Content string
    Logs    []ExecutionLog
    Stats   TaskStats
}

func NewOrchestrator(cfg OrchestratorConfig, llmClient agent.LLMCaller, allSkills *skills.SkillsManager, baseTools *tools.Registry, mem memory.MemoryBackend, opts ...OrchestratorOption) (*Orchestrator, error)
func (o *Orchestrator) Run(ctx context.Context, input string) (string, error)

```

**3. 模块详解**
Orchestrator 更像协作辅助器，而不是主控制器。它适用于复杂任务或多代理并行场景，但不应替代 Main Agent 作为统一对外决策入口。其定位应是“可选协作增强层”。



### 9）PersistentSubagentRegistry（差异化架构设计）

**1. 模块作用与用途**
PersistentSubagentRegistry 提供持久子代理的注册、索引、匹配和运行能力，为 Main Agent 提供稳定可复用的专长代理集合。

**2. 模块规格**

```
type PersistentSubagentRegistryOptions struct {
    ConfigPath        string
    DefaultWorkingDir string
    LLM               agent.LLMCaller
    BaseSkills        *skills.SkillsManager
    BaseTools         *tools.Registry
    SessionTTL        time.Duration
}

type PersistentSubagentRegistry struct {
    // entries map[string]*persistentSubagentEntry
}

func NewPersistentSubagentRegistry(cfg config.PersistentSubagentsConfig, opts PersistentSubagentRegistryOptions) (*PersistentSubagentRegistry, error)
func (r *PersistentSubagentRegistry) Run(ctx context.Context, id string, sessionID string, history []prompt.Message, historyProvided bool, input string) (string, []agent.ToolActivity, error)
func (r *PersistentSubagentRegistry) ClearSession(sessionID string)
func (r *PersistentSubagentRegistry) History(id string, sessionID string) []prompt.Message
func (r *PersistentSubagentRegistry) RecordExchange(id string, sessionID string, userInput string, response string)
func (r *PersistentSubagentRegistry) Match(input string, preferred string) (PersistentSubagentView, string, bool)
func (r *PersistentSubagentRegistry) List() []PersistentSubagentView
func (r *PersistentSubagentRegistry) Get(id string) (PersistentSubagentView, bool)
func (r *PersistentSubagentRegistry) Close()

```

**3. 模块详解**
持久子代理通常拥有明确领域、独立技能和可持续复用的会话与工作目录。Registry 负责维护这些代理的可见列表和执行入口，使 Main Agent 能像调用专职执行单元一样调用它们。它本身不应取代 Main Agent 的中心决策地位，而是作为被统一调度的执行资源池。



### 10）TemporarySubagentManager（差异化架构设计）

**1. 模块作用与用途**
TemporarySubagentManager 提供临时子代理的创建、复用、生命周期记录和回收能力，用于处理短期、一次性或突发复杂任务。

**2. 模块规格**

```
type TemporarySubagentManagerOptions struct {
    LLM             agent.LLMCaller
    Memory          memory.MemoryBackend
    BaseSkills      *skills.SkillsManager
    BaseTools       *tools.Registry
    PermissionLevel string
    WorkDir         string
    WorkingDir      string
    TTL             time.Duration
}

type TemporarySubagentManager struct {
    // manager, lifecycle
}

func NewTemporarySubagentManager(opts TemporarySubagentManagerOptions) *TemporarySubagentManager
func (m *TemporarySubagentManager) Run(ctx context.Context, sessionID string, history []prompt.Message, historyProvided bool, input string) (string, []agent.ToolActivity, string, error)
func (m *TemporarySubagentManager) ClearSession(sessionID string)

```

**3. 模块详解**
临时子代理不强调长期身份和稳定配置，而强调按需生成、快速执行和及时回收。它适合承担临时性工作负载，减轻主代理上下文压力。其使用时机应由 Main Agent 统一决定，而不是由外部入口直接硬编码选择。



## 3.6 插件与扩展层

### 1）Plugin Registry

**1. 模块作用与用途**
Plugin Registry 负责加载插件清单，并维护已启用插件列表

**2. 模块规格**

```
type Manifest struct {
    ID       string
    Name     string
    Version  string
    Kind     string
    Tools    []ToolSpec
    Ingress  []IngressSpec
    Channels []ChannelSpec
    Apps     []AppSpec
    // 其他 manifest 字段
}

type Registry struct {
    // manifests, enabled, policy, workflows 等
}

func NewRegistry(cfg config.PluginsConfig) (*Registry, error)
func (r *Registry) List() []Manifest
func (r *Registry) EnabledPluginNames() []string
func (r *Registry) ListAppWorkflows() []AppWorkflowInfo
func (r *Registry) ResolveWorkflowMatches(query string, limit int) []AppWorkflowMatch
func (r *Registry) ResolveWorkflowMatchesWithPairings(query string, limit int, pairings []*appstore.Pairing) []AppWorkflowMatch
func (r *Registry) RegisterToolPlugins(registry *tools.Registry, baseDir string)

```

**3. 模块详解**
Registry 是插件层的核心目录模块，用于发现、校验和索引插件清单。它不直接执行插件功能，而是为后续 Plugin Runner、能力层和输入层提供插件注册数据基础。



### 2）Plugin Runner

**1. 模块作用与用途**
Plugin Runner 负责把工具、渠道、ingress 等插件能力注册到系统内部，并在需要时执行插件。

**2. 模块规格**

```
type IngressRunner struct {
    Manifest Manifest
    // baseDir 等
}

type ChannelRunner struct {
    Manifest Manifest
}

type AppRunner struct {
    Manifest Manifest
}

func (r *Registry) IngressRunners(baseDir string) []IngressRunner
func (r *Registry) ChannelRunners(baseDir string) []ChannelRunner
func (r *Registry) AppRunners(baseDir string) []AppRunner
func (r *Registry) SurfaceRunners(baseDir string) []SurfaceRunner
func (r *Registry) RegisterAppPlugins(registry *tools.Registry, baseDir string, configPath string)

```

**3. 模块详解**
Runner 是插件运行时桥梁。通过它，插件可作为工具接入能力层，也可以作为渠道或 ingress 接入输入层，从而扩展系统边界。它承担的是“执行和接线”的职责。



### 3）Extension Registry

**1. 模块作用与用途**
Extension Registry 负责加载扩展清单并维护扩展注册表，尤其适用于渠道与外部入口扩展。

**2. 模块规格**

```
type Manifest struct {
    ID         string
    Name       string
    Version    string
    Kind       string
    Channels   []string
    Entrypoint string
    Permissions []string
}

type Extension struct {
    Manifest Manifest
    Enabled  bool
    Path     string
}

type Registry struct {
    // extensionsDir, items
}

func NewRegistry(extensionsDir string) *Registry
func (r *Registry) Discover() ([]Manifest, error)
func (r *Registry) Register(ext *Extension)
func (r *Registry) Get(id string) (*Extension, bool)
func (r *Registry) List() []*Extension
func (r *Registry) ListByKind(kind string) []*Extension
func (r *Registry) Enable(id string) error
func (r *Registry) Disable(id string) error
func (r *Registry) LoadAll() error

```

**3. 模块详解**
Extension Registry 与 Plugin Registry 类似，但更偏向输入侧接入扩展。它让系统能够在不侵入核心代码的前提下增加新的消息渠道和外部接入能力，是输入层生态扩展的重要基础。



### 4）外部插件目录

**1. 模块作用与用途**
外部插件目录提供本地插件存放位置，是插件被发现和加载的物理入口。

**2. 模块规格**

```
// 文件系统契约模块，主要由 Plugin Registry 消费
type plugin.Manifest struct { /* 插件清单结构 */ }

func NewRegistry(cfg config.PluginsConfig) (*Registry, error)
func (r *Registry) loadDir(dir string) error

```

**3. 模块详解**
该目录不是逻辑执行模块，但它是插件机制得以成立的基础设施。统一目录结构降低了插件发布、安装和运维复杂度，也使动态发现与批量管理成为可能。



### 5）外部扩展目录

**1. 模块作用与用途**
外部扩展目录提供渠道扩展和外部接入能力的存放位置。

**2. 模块规格**

```
// 文件系统契约模块，主要由 Extension Registry 消费
type extension.Manifest struct { /* 扩展清单结构 */ }

func NewRegistry(extensionsDir string) *Registry
func (r *Registry) Discover() ([]Manifest, error)
func (r *Registry) LoadAll() error

```

------

**3. 模块详解**
它是输入层扩展生态的物理承载目录。与插件目录类似，这一目录使得新的渠道接入或外围能力可以通过目录约定方式接入系统，而不要求改动主工程主体。



## 3.7 状态与治理层（含运维）

### 1）Config

**1. 模块作用与用途**
Config 负责加载、校验、归一化配置并管理 profile。

**2. 模块规格**

```
type Config struct {
    MCP            MCPConfig
    LLM            LLMConfig
    Agent          AgentConfig
    Delegation     DelegationConfig
    PersistentSubagents PersistentSubagentsConfig
    Skills         SkillsConfig
    Memory         MemoryConfig
    Gateway        GatewayConfig
    Sandbox        SandboxConfig
    Plugins        PluginsConfig
    Channels       ChannelsConfig
    Security       SecurityConfig
    Orchestrator   OrchestratorConfig
    // 其他配置段
}

type LLMConfig struct {
    Provider string
    Model    string
    APIKey   string
    BaseURL  string
    Routing  ModelRoutingConfig
}

type RoutingConfig struct {
    Mode  string
    Rules []ChannelRoutingRule
}

func Load(path string) (*Config, error)
func (c *Config) Save(path string) error
func (c *Config) Validate() error

```

**3. 模块详解**
Config 是系统运行参数的统一来源。它不仅决定模型、工具、渠道和安全策略，也决定路由和运行时初始化行为，因此是所有层共享的基础状态模块。



### 2）Secrets

**1. 模块作用与用途**
Secrets 负责管理密钥存储、激活快照和运行时密钥解析。

**2. 模块规格**

```
type Store struct {
    // secrets, snapshots, locks, audit, rotation policies
}

func NewStore(cfg *StoreConfig) (*Store, error)
func (s *Store) GetSecret(key string, scope SecretScope, scopeRef string) (*SecretEntry, bool)
func (s *Store) SetSecret(entry *SecretEntry) error
func (s *Store) DeleteSecret(key string, scope SecretScope, scopeRef string) error
func (s *Store) CreateSnapshot(source string) (*Snapshot, error)

type RuntimeSnapshot struct {
    // secrets + source + metadata
}

type ActivationManager struct {
    // store, activeSnapshot, fallback, recovery 等
}

func NewActivationManager(store *Store, initialSnap *RuntimeSnapshot) *ActivationManager
func NewActivationManagerWithFallback(store *Store, initialSnap *RuntimeSnapshot, fbCfg *FallbackConfig) *ActivationManager
func (am *ActivationManager) ValidateStartup(cfg *StartupConfig) error
func (am *ActivationManager) AccessSecret(key string, actor string) (*SecretEntry, error)
func (am *ActivationManager) RotateSecret(req *RotationRequest) (*RotationResult, error)
func (am *ActivationManager) Status() map[string]interface{}

```

**3. 模块详解**
Secrets 的重点是把“敏感配置”与普通配置分离，并在运行时按需安全注入。这样既减少明文暴露风险，也方便在不同环境下复用统一配置模板。



### 3）Memory

**1. 模块作用与用途**
Memory 负责读写长期记忆和对话记忆，为代理保留可跨轮次复用的上下文。

**2. 模块规格**

```
type MemoryEntry struct {
    ID        string
    Timestamp time.Time
    Type      string
    Role      string
    Content   string
    Metadata  map[string]string
}

type MemoryBackend interface {
    Init() error
    Add(entry MemoryEntry) error
    Get(id string) (*MemoryEntry, error)
    Delete(id string) error
    List() ([]MemoryEntry, error)
    Search(query string, limit int) ([]MemoryEntry, error)
    GetConversationHistory(limit int) ([]MemoryEntry, error)
    AddReflection(content string, metadata map[string]string) error
    AddFact(content string, metadata map[string]string) error
    FormatAsMarkdown() (string, error)
    GetStats() (map[string]int, error)
    Close() error
}

type VectorBackend interface {
    VectorSearch(queryEmbedding []float64, limit int, threshold float64) ([]VectorEntry, error)
    HybridSearch(query string, queryEmbedding []float64, limit int, vectorWeight float64) ([]HybridSearchResult, error)
    StoreEmbedding(memoryID string, embedding []float64) error
}

func NewFileMemory(workDir string) *FileMemory
func NewMemoryBackend(cfg Config) (MemoryBackend, error)
func DefaultConfig(workDir string) Config

```

**3. 模块详解**
Memory 是代理具备连续性的重要基础。与 SessionManager 维护的短期会话历史不同，Memory 更偏向中长期上下文沉淀，可在后续推理和任务执行中被重新检索和利用。



### 4）QMD

**1. 模块作用与用途**
QMD 提供结构化数据表和记录读写能力，为系统保存结构化运行数据。

**2. 模块规格**

```
type ClientConfig struct {
    BaseURL    string
    APIToken   string
    HTTPClient *http.Client
    Retry      int
}

type Client struct {
    // cfg, httpClient
}

func NewClient(cfg ClientConfig) *Client
func (c *Client) Ping(ctx context.Context) error
func (c *Client) CreateTable(ctx context.Context, name string, columns []string) error
func (c *Client) Insert(ctx context.Context, table string, record *Record) error
func (c *Client) Get(ctx context.Context, table, id string) (*Record, error)
func (c *Client) Update(ctx context.Context, table string, record *Record) error
func (c *Client) Delete(ctx context.Context, table, id string) error
func (c *Client) List(ctx context.Context, table string, limit int) ([]*Record, error)
func (c *Client) Query(ctx context.Context, table, field string, value any, limit int) ([]*Record, error)

```

**3. 模块详解**
QMD 的定位是结构化状态存储补充层。它适合承载表格式数据、记录型数据和需要查询筛选的状态，不宜被普通文件存储或记忆系统完全替代。



### 5）Audit

**1. 模块作用与用途**
Audit 负责记录工具调用、审批事件和关键操作轨迹。

**2. 模块规格**

```
type Event struct {
    Timestamp time.Time
    AgentName string
    Action    string
    Data      map[string]any
}

type Logger struct {
    // path, agentName
}

func New(path string, agentName string) *Logger
func (l *Logger) LogTool(toolName string, input map[string]any, output string, err error)
func (l *Logger) LogApprovalRequest(approval *Approval) error
func (l *Logger) LogApprovalDecision(approval *Approval) error
func (l *Logger) LogSecurityAssessment(result SecurityAssessmentResult) error
func (l *Logger) Append(event Event) error
func (l *Logger) Tail(limit int) ([]Event, error)

```

**3. 模块详解**
Audit 保证系统具备“发生过什么”的可追踪能力。它对安全分析、问题排查和合规治理都很重要，尤其在系统具备命令执行、外部访问和自动化控制能力时更不可缺少。



### 6）Security / Policy

**1. 模块作用与用途**
Security / Policy 提供权限、命令、路径、网络等治理规则，用于约束系统行为边界。

**2. 模块规格**

```
type Authenticator struct {
    // users, tokens
}

type Token struct {
    ID        string
    UserID    string
    ExpiresAt time.Time
}

type User struct {
    ID       string
    Username string
    Password string
    Role     string
}

func New() *Authenticator
func (a *Authenticator) Login(ctx context.Context, username, password string) (string, error)
func (a *Authenticator) Validate(tokenID string) (*Token, error)
func (a *Authenticator) Logout(tokenID string) error
func (a *Authenticator) Register(user *User)

type Policy struct {
    Role     string
    Resource string
    Action   string
}

type Authorizer struct {
    // policies
}

func NewAuthorizer() *Authorizer
func (a *Authorizer) AddPolicy(policy Policy)
func (a *Authorizer) Can(role, resource, action string) bool

type PolicyOptions struct { /* allow/deny paths, egress, plugins 等 */ }
type PolicyEngine struct { /* path/network/plugin policy */ }
type PrivacyEngine struct { /* privacy domain classifier */ }

func NewPolicyEngine(opts PolicyOptions) *PolicyEngine
func NewPrivacyEngine(opts PrivacyOptions) *PrivacyEngine
func (p *PolicyEngine) CheckReadPath(path string) error
func (p *PolicyEngine) CheckWritePath(path string) error
func (p *PolicyEngine) CheckCommandCwd(path string) error
func (p *PolicyEngine) CheckEgressURL(targetURL string) error
func (p *PolicyEngine) ValidatePluginPermissions(pluginName string, permissions []string) error

```

**3. 模块详解**
它是系统治理能力的规则引擎部分。无论是工具调用、命令执行还是资源访问，最终都需要经过策略约束，以确保自动化能力在安全边界内运行。



### 7）Sandbox

**1. 模块作用与用途**
Sandbox 为工具和命令执行提供隔离边界，控制文件系统、进程和外部访问能力。

**2. 模块规格**

```
type SandboxScope struct {
    SessionID string
    Channel   string
    Agent     string
    Workspace string
}

type SandboxManager struct {
    // cfg, workingDir, local/docker backends
}

func NewSandboxManager(cfg config.SandboxConfig, workingDir string) *SandboxManager
func (m *SandboxManager) Enabled() bool
func (m *SandboxManager) ResolveExecution(ctx context.Context, requestedCwd string) (string, func(context.Context, string) (*exec.Cmd, error), error)

```

------

**3. 模块详解**
Sandbox 的核心价值在于把高风险执行行为放入受控环境。它与审批、策略共同构成执行安全三角，确保即使代理具备强自动化能力，也不会轻易突破预设资源边界。



### 8）Observability

**1. 模块作用与用途**
Observability 提供日志、指标、追踪、健康检查和 pprof 支持，用于观测系统运行状态。

**2. 模块规格**

```
type Logger struct {
    // slog/logger 封装
}

type Config struct {
    Level   string
    JSON    bool
    Output  string
    Service string
}

func NewLogger(cfg Config) (*Logger, error)
func (l *Logger) Trace(msg string, attrs ...any)
func (l *Logger) Event(name string, attrs ...any)
func (l *Logger) Request(method, path string, attrs ...any)
func (l *Logger) Response(method, path string, status int, durationMs int64, attrs ...any)
func (l *Logger) Error(msg string, attrs ...any)
func (l *Logger) Info(msg string, attrs ...any)

type HealthChecker struct {
    // version, checks, details
}

func NewHealthChecker(version string) *HealthChecker
func (hc *HealthChecker) Register(name string, fn CheckFunc)
func (hc *HealthChecker) Check(ctx context.Context) *HealthReport
func (hc *HealthChecker) ReadyHandler() http.HandlerFunc
func (hc *HealthChecker) LiveHandler() http.HandlerFunc

type Registry struct { /* metrics registry */ }

func NewRegistry() *Registry
func (r *Registry) Counter(name, help string, labels map[string]string) *Counter
func (r *Registry) Gauge(name, help string, labels map[string]string) *Gauge
func (r *Registry) Histogram(name, help string, labels map[string]string) *Histogram
func (r *Registry) PrometheusFormat() string

```

**3. 模块详解**
Observability 是系统“看见自己”的能力基础。它不仅服务于错误排查，也服务于性能分析、容量评估和长期运行监控，是状态与治理层中的运维支撑能力。



### 9）Cron Scheduler

**1. 模块作用与用途**
Cron Scheduler 负责定时任务调度与调度状态持久化。

**2. 模块规格**

```
type Task struct {
    ID           string
    Name         string
    Schedule     string
    Command      string
    Input        map[string]interface{}
    Agent        string
    Workspace    string
    Enabled      bool
    Timezone     string
    MaxRetries   int
    RetryBackoff string
    Timeout      int
    CreatedAt    time.Time
    UpdatedAt    time.Time
    LastRun      *time.Time
    NextRun      *time.Time
}

type TaskRun struct {
    ID        string
    TaskID    string
    StartTime time.Time
    EndTime   *time.Time
    Status    string
    Result    string
    Error     string
    Output    string
    Retries   int
    Cancelled bool
}

type Executor interface {
    Execute(ctx context.Context, cmd string, input map[string]interface{}) (string, error)
}

type TaskPersister interface {
    SaveTasks(tasks []*Task) error
    LoadTasks() ([]*Task, error)
    SaveRuns(runs []*TaskRun) error
    LoadRuns() ([]*TaskRun, error)
}

func NewScheduler(executor Executor) *Scheduler
func (s *Scheduler) SetPersister(p TaskPersister)
func (s *Scheduler) LoadPersisted() error
func (s *Scheduler) Start() error
func (s *Scheduler) Stop()
func (s *Scheduler) AddTask(task *Task) (string, error)
func (s *Scheduler) UpdateTask(task *Task) error
func (s *Scheduler) DeleteTask(taskID string) error
func (s *Scheduler) RunTaskNow(taskID string) error
func (s *Scheduler) GetTaskRuns(taskID string) []*TaskRun
func (s *Scheduler) GetRunHistory(taskID string, limit int) []*TaskRun
func (s *Scheduler) Stats() map[string]interface{}
func ValidateCronExpression(expr string) (string, error)
func NextRunTimes(schedule string, from time.Time, count int) ([]time.Time, error)

```

**3. 模块详解**
该模块使系统能够从“被动响应输入”扩展到“主动定时执行”。它适合周期巡检、自动任务、批处理和后台维护工作，是系统长期自治能力的重要组成部分。



### 10）Setup / Onboard / Doctor

**1. 模块作用与用途**
Setup / Onboard / Doctor 提供初始化引导、provider 设置和环境诊断能力，帮助用户完成首次配置和问题排查。

**2. 模块规格**

```
type OnboardOptions struct {
    Interactive       bool
    CheckConnectivity bool
    Stdin             io.Reader
    Stdout            io.Writer
}

type OnboardResult struct {
    Config  *config.Config
    Report  *Report
    Created bool
}

func RunOnboarding(ctx context.Context, configPath string, opts OnboardOptions) (*OnboardResult, error)

type CheckResult struct {
    ID          string
    Title       string
    Severity    Severity
    Message     string
    Detail      string
    Hint        string
    Fixable     bool
    FixAction   string
    FixPriority int
}

type Report struct {
    ConfigPath string
    StartedAt  time.Time
    FinishedAt time.Time
    Checks     []CheckResult
}

type DoctorOptions struct {
    CheckConnectivity bool
    CreateMissingDirs bool
    AutoFix           bool
}

func RunDoctor(ctx context.Context, configPath string, opts DoctorOptions) (*Report, *config.Config, error)
func (r *Report) Add(check CheckResult)
func (r *Report) ErrorCount() int
func (r *Report) WarningCount() int
func (r *Report) HasErrors() bool
func (r *Report) FixAll(configPath string) ([]FixResult, error)

```

**3. 模块详解**
这一模块解决的是“系统怎么第一次被正确用起来，以及出问题时怎么快速定位”的问题。`Onboard` 负责首次初始化和 provider 配置落地，`Doctor` 负责环境检查、目录检查、连接检查和自动修复建议。它们让系统不仅能运行，还能被更稳定地安装、诊断和维护，因此是状态与治理层中面向可用性与可运维性的最后一环。



## 4. OpenClaw 与 AnyClaw 的结构差异

| 维度       | OpenClaw           | AnyClaw                                       |
| ---------- | ------------------ | --------------------------------------------- |
| 入口心智   | 更偏平台控制面     | 兼容控制面，同时强化本地 CLI / 本地执行       |
| Main Agent | 强中心化           | 强中心化，但已预留主/子代理委托层             |
| 技能形态   | 偏平台能力         | 内置 skill + 本地 skill + `skill_*` tool 并存 |
| 执行能力   | 更偏平台级能力管理 | 本地文件、命令、浏览器、桌面能力更强          |
| 治理方式   | 更偏平台规则       | 本地 policy / sandbox / approval / audit 更重 |
| 运行时     | 更偏服务化         | Go 运行时 + workspace 本地化更明显            |
