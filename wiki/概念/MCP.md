---
type: concept
title: "MCP"
created: 2026-12-02
updated: 2026-12-02
tags:
  - 概念
  - MCP
  - Agent
status: seed
related:
  - "[[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA 逆向工程 MCP 手册]]"
  - "[[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard]]"
  - "[[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|Obsidian + Claude Code 实战]]"
  - "[[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]]"
  - "[[wiki/概念/Agent Skill|Agent Skill]]"
sources:
  - ".raw/AI相关学习资料/REA逆向工程MCP工具学习手册.md"
  - ".raw/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践.html"
  - ".raw/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md"
  - ".raw/AI相关学习资料/大模型必学基础知识.md"
---

# MCP

**一句话结论：MCP 是把「AI 应用 × 外部系统」的 N 套私有适配收敛成一套标准连接层的开放协议——它解决「连得上」，不解决「做得对」。**

## 定义

MCP（Model Context Protocol，模型上下文协议）是连接 AI 应用与外部系统的开源标准。官方类比是 **「AI 应用的 USB-C 接口」**：左侧接 Claude Code、Claude Desktop、VS Code 等宿主，右侧接数据库、Git、Slack、本地工具等数据源与能力。

在没有 MCP 之前，每个 AI 应用对接 N 个外部系统要写 N 套适配代码，是 **M×N 问题**；MCP 把它变成 **M+N**——外部系统实现一次 Server，所有支持 MCP 的宿主都能接入。

| 角色 | 职责 | 例子 |
|---|---|---|
| **Host（宿主）** | 协调一个或多个 MCP 客户端的 AI 应用 | Claude Code、Claude Desktop、VS Code |
| **Client（客户端）** | 维持与某个 Server 的连接，为 Host 取上下文 | Host 为每个 Server 实例化一个专用 Client（一一对应） |
| **Server（服务器）** | 向客户端提供工具、资源、提示词 | 本地进程（STDIO）或远程服务（Streamable HTTP） |

## 原理

### 1. 服务端三大原语

| 原语 | 含义 | 典型用途 | 调用 |
|---|---|---|---|
| **Tools** | 可执行的动作，可能有副作用 | 文件操作、API 调用、数据库查询 | `tools/list` 发现，`tools/call` 执行 |
| **Resources** | 只读素材，作为上下文注入 | 文件内容、数据库记录 | `resources/list` / `resources/read` |
| **Prompts** | 预置的交互模板 | 调查流程、少样本示例 | `prompts/list` / `prompts/get` |

一句话区分：**Tools 是「动作」，Resources 是「素材」，Prompts 是「模板」。**

### 2. 一次调用的链路

一次调用是 `initialize` 协商 → `tools/list` 发现 → 模型选工具与参数 → `tools/call` 执行 → 结果回到上下文。Server 可用 `notifications/*/list_changed` 通告清单变化；`completion/complete` 只为引导式 Prompt 的参数补全，不作用于任意工具参数。

### 3. 两种传输与真实边界

| 传输 | 场景 | 特点 |
|---|---|---|
| **STDIO** | 本地进程 | 无网络开销、性能最佳；REA 实测固定 **10 MiB 接收缓冲** |
| **Streamable HTTP** | 远程服务 | HTTP POST + 可选 SSE，支持标准 HTTP 认证，推荐 OAuth 取令牌 |

工程上必须知道的三个限制：

- **Schema 体积**：单个工具的参数 schema 超过约 **13–15 KB** 时，部分 function-calling 提供方会拒绝请求；REA 提供 `compact` 配置压到 **13,312 字节**预算内。
- **结构化错误**：好的 Server 返回带原因的 `ambiguous`、`provider_unavailable`、`resource_constraint`，而不是崩溃或静默降级。
- **结果进入上下文**：MCP 本地分析不等于数据不外流——工具返回的内容会进入模型上下文，敏感目标需自行评估。
- **会话与快照**：一次分析一个 Session，Provider 在会话内不可变；任何写操作（即使失败）都会使快照失效——副作用不可回滚。

### 4. 测试重点：按维度分组，不按接口分组

| 维度 | 测试点 |
|---|---|
| **协议合规** | `tools/list` 是否返回完整清单（含不可用工具）；通知、能力范围是否正确 |
| **工具契约** | schema 无不可达递归；示例是合法输入；按名字绑定处理器，不靠目录顺序 |
| **依赖与可用性** | 引擎缺失时返回结构化错误与可操作指引 |
| **会话与状态** | 打开/关闭配对；快照复用与失效；会话互斥 |
| **资源边界** | 超限后数据不丢；区分「客户端截断」与「Server 超限」 |
| **安全边界** | Prompt 参数是**不可信的选择数据，不是指令也不是授权**；不越权读路径 |
| **兼容性** | 紧凑 schema、严格/宽松 JSON 客户端差异、平台差异 |

## 常见误区

1. **把 MCP 当成工具或插件本身**——MCP 是连接协议；真正执行动作的是 Tool，真正把一类任务做对的是 Skill。
2. **以为 MCP Server 一定联网、一定上传数据**——REA 的分析完全在本机运行；但返回结果会进入模型上下文，隐私边界要单独评估。
3. **能调用成功就算通过**——协议合规、契约、权限、资源边界、错误语义都是独立测试面；把 `tools/list` 当可用清单也是常见误判，它按规范会包含当前不可用的工具。

## 在本库中的位置

- **扩展层的「连得上」**：与 [[wiki/概念/Agent Skill|Agent Skill]]（做得对）、Tool（做得了）、Prompt（说得清）共同组成能力扩展面。
- **本库有三个互补样本**：[[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA 逆向工程 MCP 手册]]是生产级 Server 的完整解剖；[[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard]]提供 MCP 安全扫描（MCP01–MCP10 + 名称混淆、Rug Pull、工具遮蔽）；[[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|Obsidian + Claude Code 实战]]展示了 MCP 如何让 AI 直接检索、读取、写入知识库。
- **协议基础不在本页**：三层参与者、三大原语、两种传输的系统讲解见 [[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]]第 6 章；本页只做概念定位与工程边界。

## 关联

- [[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA 逆向工程 MCP 手册]] —— 生产级 MCP Server 的架构、证据模型与七维测试
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard]] —— MCP / Skill / Agent 的应用层安全扫描
- [[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|Obsidian + Claude Code 实战]] —— MCP 作为知识库读写接口的真实用例
- [[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]] —— MCP 协议原语、传输与测试维度的前置理论
- [[wiki/概念/Agent Skill|Agent Skill]] 与 [[wiki/概念/Agentic Loop|Agentic Loop]] —— Skill 可编排 MCP 工具，MCP 则是 Loop 触达外部系统的连接层

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/概念/Agentic Loop|Agentic Loop]] — 标签关联：Agent
- [[wiki/概念/Agent Skill|Agent Skill]] — 标签关联：Agent
- [[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]] — 标签关联：Agent
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — Claude Code主题关联
- [[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA逆向工程MCP工具学习手册]] — 标签关联：MCP
- [[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|用Obsidian+Claude Code解决Git推送问题的实战记录]] — Claude Code主题关联
- [[wiki/概念/Reward Hacking|Reward Hacking]] — 标签关联：Agent
- [[wiki/概念/LLM评测|LLM评测]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
