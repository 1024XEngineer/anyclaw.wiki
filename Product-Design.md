# 📘 AnyClaw Product Design（产品设计文档）

---

## 1. 产品概述（Product Overview）

### 1.1 产品定义

AnyClaw 是一个基于 OpenClaw Runtime 构建的、面向普通用户的：

> AI Agent 应用平台（AI Application Platform）

其核心目标是将 OpenClaw 的底层 Agent 能力，转化为：
- 可使用的应用（Application）
- 可复用的能力（Assets）
- 可分发的生态（Marketplace）

---

### 1.2 与 OpenClaw 的本质区别

| 维度 | OpenClaw | AnyClaw |
|------|----------|--------|
| 定位 | Agent 执行框架 | AI 应用平台 |
| 用户 | 开发者 | 普通用户 |
| 使用方式 | CLI / 配置驱动 | 可视化界面 |
| 能力形态 | Skill / Agent | 应用（App） |
| 交互方式 | 单 Agent | 单 / 多 Agent（群聊） |
| 分发机制 | 无 | 应用商店 |
| 使用门槛 | 高 | 低 |

👉 核心差异总结：

> OpenClaw 解决“如何构建 Agent”，  
> AnyClaw 解决“如何让用户使用 Agent”。

---

## 2. 产品设计目标（Design Goals）

AnyClaw 产品设计围绕以下三大目标展开：

### 2.1 可视化（Usability）
- 提供图形化界面
- 隐藏底层复杂配置（Skill / Model / Tool）
- 支持普通用户直接使用

---

### 2.2 资产化（Assetization）
- Skill、Workflow、Agent 封装为标准化资源
- 支持复用与组合
- 支持跨应用调用

---

### 2.3 平台化（Platformization）
- 构建应用分发体系（App Store）
- 支持安装、更新、管理
- 支持生态扩展

---

## 3. 整体产品架构（Product Architecture）

AnyClaw 在 OpenClaw 之上构建四层产品架构：

### 3.1 分层结构

1. Application Layer（应用层）
2. Interaction Layer（交互层）
3. Capability Layer（能力层）
4. Runtime Layer（OpenClaw）

---

### 3.2 架构升级说明（相对 OpenClaw）

| 层级 | OpenClaw | AnyClaw 升级 |
|------|----------|-------------|
| Runtime | Agent / Skill / Channel | 保留 |
| Capability | Skill | 增加 Workflow / App |
| Interaction | CLI / 简单 UI | 引入工作台 + 群聊 |
| Application | 无 | 引入 App Store |

---

## 4. 核心功能模块设计

---

## 4.1 应用商店（App Store）

### 功能定义
提供 AI 应用的分发与管理能力。

---

### 核心功能
- 应用浏览（分类 / 推荐）
- 应用详情展示
- 一键安装 / 卸载
- 已安装应用管理

---

### 应用内容结构

应用由以下组件构成：

- Agent 配置
- Skill 集合
- 模型策略
- UI 工作台
- 任务逻辑（Workflow）

---

### 与 OpenClaw 差异

| OpenClaw | AnyClaw |
|----------|--------|
| 无分发机制 | 提供应用市场 |
| Skill 分散 | 应用级封装 |
| 无安装概念 | 支持一键安装 |

---

## 4.2 频道系统（Channel System）

### 功能定义
频道系统是 AnyClaw 的核心交互模型，用于替代 OpenClaw 原始任务系统。

---

### 频道类型

#### 1）单 Agent 频道（Private Channel）
- 用户 ↔ 单个 Agent
- 用于简单任务与日常对话

---

#### 2）多 Agent 频道（Group Channel）⭐核心创新

- 用户 + 多个 Agent
- 支持 Agent 之间协作

---

### 与 OpenClaw 差异

| OpenClaw | AnyClaw |
|----------|--------|
| 单 Agent 执行 | 多 Agent 协作 |
| 无协作机制 | Agent 可互相通信 |
| 无群聊模型 | 引入群聊系统 |

---

## 4.3 多 Agent 协作机制（Multi-Agent Collaboration）

---

### 4.3.1 信息共享机制

- 所有 Agent 可读取群聊上下文
- 可查看其他 Agent 输出
- 支持信息引用与反馈

---

### 4.3.2 多模型协同

每个 Agent 可绑定不同模型：

- OpenAI
- Qwen
- 本地模型

👉 实现“模型能力互补”

---

### 4.3.3 协作模式

#### （1）并行生成
多个 Agent 同时生成不同结果

#### （2）互评优化
Agent 之间互相评估并改进结果

#### （3）讨论推理
Agent 进行多轮讨论，完成复杂分析

---

### 4.3.4 示例：论文生成

流程：

1. 用户输入任务
2. 多 Agent 分别生成结果
3. Agent 互相查看输出
4. 进行优化整合
5. 输出最终结果

---

### 功能价值

- 提高结果质量
- 降低单模型偏差
- 支持复杂任务推理

---

## 4.4 工作台（Workspace）

### 功能定义
每个应用 / 频道对应一个独立工作空间。

---

### 核心功能
- 输入区（任务输入）
- 执行区（对话 / 日志）
- 结果区（输出展示）
- 历史记录

---

### 与 OpenClaw 差异

| OpenClaw | AnyClaw |
|----------|--------|
| 无统一 UI | 提供工作台 |
| 状态不可见 | 可视化执行过程 |

---

## 4.5 Skill 与能力体系

### 功能定义
继承 OpenClaw Skill 机制，并进行产品化封装。

---

### 核心功能
- Skill 插件加载
- Skill 组合使用
- 应用内自动调用

---

### 升级点

| OpenClaw | AnyClaw |
|----------|--------|
| Skill 面向开发者 | Skill 面向应用 |
| 配置复杂 | UI 封装 |
| 分散使用 | 应用内集成 |

---

## 4.6 模型管理系统

### 功能
- 多模型接入
- Agent 绑定模型
- 模型切换

---

### 差异点
- OpenClaw：开发者配置
- AnyClaw：用户可视化选择

---

## 5. 核心用户流程（User Flow）

---

### 5.1 应用使用流程

1. 进入 App Store  
2. 浏览应用  
3. 安装应用  
4. 进入工作台  
5. 执行任务  

---

### 5.2 多 Agent 协作流程

1. 创建群聊  
2. 添加 Agent  
3. 分配模型  
4. 输入任务  
5. Agent 协作执行  
6. 输出结果  

---

## 6. 核心产品优势

---

### 6.1 相比 OpenClaw

- 降低使用门槛（无代码）
- 提供完整产品体验
- 支持应用分发

---

### 6.2 核心创新点

- 多 Agent 群聊协作机制 ⭐
- 应用商店 ⭐
- 应用包机制 ⭐

---

## 7. 总结

---

AnyClaw 在 OpenClaw 基础上完成三项关键升级：

1. 从“框架”升级为“产品”
2. 从“能力”升级为“应用”
3. 从“单 Agent”升级为“多 Agent 协作”

---

### 一句话总结

> AnyClaw = OpenClaw + 应用平台 + 多 Agent 协作 + 可视化体验

---
请参考 Issue [#31](https://github.com/1024XEngineer/anyclaw/issues/31)。
请参考 Issue [#32](https://github.com/1024XEngineer/anyclaw/issues/32)。
请参考 Issue [#34](https://github.com/1024XEngineer/anyclaw/issues/34)。