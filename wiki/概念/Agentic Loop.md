---
type: concept
title: "Agentic Loop"
created: 2026-12-02
updated: 2026-12-02
tags:
  - 概念
  - Agent
status: seed
related:
  - "[[wiki/语雀/claude-code/Loop Engineering（循环工程）|循环工程]]"
  - "[[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering]]"
  - "[[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|驾驭工程]]"
  - "[[wiki/概念/MCP|MCP]]"
  - "[[wiki/概念/Agent Skill|Agent Skill]]"
sources:
  - ".raw/AI相关学习资料/Graph Engineering从概念到测试落地.md"
  - ".raw/yuque/Loop Engineering（循环工程）.md"
  - ".raw/yuque/Harness Engineering（驾驭工程）.md"
---

# Agentic Loop

**一句话结论：Agentic Loop 是把「生成一次答案」变成「用验证信号驱动的迭代收敛」的最小运行单元——它决定的不是模型多聪明，而是任务能不能自己走到「可验收」。**

## 定义

Agentic Loop（智能体循环）指 Agent 围绕一个目标，反复执行「意图 → 上下文 → 行动 → 观察 → 调整」，直到验证信号满足或触发停止条件的运行结构。

Loop Engineering 是在这个内循环之外，再设计一层负责触发、分派、验证、记录状态的外循环。核心思想不是手动给 Agent 写提示词，而是**设计让 Agent 自己提示自己、自己验证自己、自己修正自己的闭环系统**。

| 层级 | 谁驱动 | 做什么 |
|---|---|---|
| **内循环** | Agent 自身 | 读文件 → 改代码 → 跑测试 → 读错误 → 再修改 |
| **外循环** | 你设计的系统 | 发现任务 → 分派 Agent → 验证结果 → 记录状态 → 下一轮 |

## 原理

### 1. 五阶段闭环

| 阶段 | 做什么 | 典型信号来源 |
|---|---|---|
| **意图 Intent** | 定义成功是什么、约束是什么 | 开发者、Issue、CI 报告 |
| **上下文 Context** | 收集代码、文档、报错、规范 | 代码库、测试输出、历史对话 |
| **行动 Action** | 编辑文件、运行命令、调用工具 | Agent 自主执行 |
| **观察 Observation** | 获取测试结果、编译错误、Diff | 测试框架、类型检查、CI、Review |
| **调整 Adjustment** | 根据观察更新计划，进入下一轮 | 下一轮内循环 |

关键不在任何单个步骤，而在**闭环**：测试失败不只是错误消息，它是新的上下文；类型错误不只是阻断，它是关于错误假设的信号。

### 2. 三层嵌套循环

| 层级 | 频率 | 主体 | 做什么 |
|---|---|---|---|
| **Agentic Coding Loop** | 分钟级 | Agent | 拿到 Spec + Eval，写代码 → 测试 → 发现 Bug → 修复 → 再测 |
| **Developer Feedback Loop** | 小时级 | 开发者 | 审查产出，修订 Spec、补充 Eval，把认知沉淀进系统 |
| **External Feedback Loop** | 天/周级 | 真实世界 | 用户反馈、数据分析、竞品研究，校准产品方向 |

三层的关系是：外部反馈驱动开发者认知 → 认知沉淀为 Spec/Eval → Spec/Eval 驱动 Agent 编码循环。吴恩达的判断是：人的优势不是「品味」，而是**拥有更多上下文**。

### 3. 六个可运行组件

| 组件 | 作用 |
|---|---|
| **自动触发器** | Loop 的心跳：什么时候、做什么 |
| **并行隔离（Worktree）** | 多个 Agent 各占独立工作目录，避免文件冲突 |
| **技能文件（Skill）** | 固化项目约定与构建步骤，避免每次从零推断 |
| **连接器（MCP）** | 读 Issue、查数据库、调 API，而不只看本地文件 |
| **Maker-Checker 子 Agent** | 写代码与检查代码分离，防止自己给自己打高分 |
| **持久记忆** | 把状态写进仓库文件，模型忘了、仓库还记得 |

### 4. 停止条件

没有显式停止条件的 Loop 不是自动化，而是空转。常见停止信号：目标测试全部通过、类型检查零错误、Review 评论处理完、可验证的 `/goal` 条件成立；同时必须设重试上限。

## 常见误区

1. **把多轮对话当 Loop**——没有验证信号与停止条件的「你一句我一句」，只是聊天，不是闭环。
2. **认为 Loop 越长越好、越自动越好**——无人值守运行的 Loop，也会无人值守地制造错误；「通过了验证」是声明，不是证明。
3. **没有验证信号就开跑**——结果是空转（反复改不收敛）、过拟合测试（测试全绿但功能错）、上下文漂移（基于过期假设继续干）。
4. **把 Loop 当架构终点**——当出现多个 Loop 目标冲突、需要并发与互相监督时，应升级为图结构，而不是继续叠加循环。
5. **认知投降**——Loop 转起来后接受它返回的任何结果，是最舒适也最危险的选择；人类仍需保留判断席位。

## 在本库中的位置

- **控制层的最小运行单元**：回答「我怎么让它自己迭代」；上游由 [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|驾驭工程]]提供护栏，横向由 [[wiki/概念/Agent Skill|Agent Skill]]提供流程知识、[[wiki/概念/MCP|MCP]]提供外部连接。
- **与 Graph 的分界**：Loop 解决「自动化」，Graph 解决「方向正确与有效治理」。本库的 [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering 笔记]]记录了单 Loop 的四类结构性缺陷（古德哈特定律、向上盲视、冲突、测量衰减）与升级路径。
- **本库的完整方法论**：[[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering（循环工程）]]给出三层嵌套、六大要素、五种 Loop 模式与四类故障模式，本页只做概念定位，不复述细节。

## 关联

- [[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering（循环工程）]] —— 三层模型、六要素、五种模式与最佳实践
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering]] —— 多 Loop 治理、三大防线与测试落地
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] —— Loop 的安全网：上下文、架构约束、反馈循环、熵管理
- [[wiki/概念/Agent Skill|Agent Skill]] —— 给 Loop 内的 Agent 一本「作业指导书」
- [[wiki/概念/MCP|MCP]] —— 让 Loop 能触达外部系统的连接层
- [[wiki/概念/Reward Hacking|Reward Hacking]] —— Loop 跑偏时最常见的失败模式

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/概念/MCP|MCP]] — 标签关联：Agent
- [[wiki/概念/Agent Skill|Agent Skill]] — 标签关联：Agent
- [[wiki/概念/Reward Hacking|Reward Hacking]] — 标签关联：Agent
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering从概念到测试落地]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering（循环工程）]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] — Claude Code主题关联
- [[wiki/概念/LLM评测|LLM评测]] — 同目录知识群
- [[wiki/概念/Token与分词|Token与分词]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
