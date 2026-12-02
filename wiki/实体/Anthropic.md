---
type: entity
title: "Anthropic"
created: 2026-12-02
updated: 2026-12-02
entity_type: organization
role: "Claude 模型与 Claude Code 的开发商"
first_mentioned: "[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计]]"
tags:
  - 实体
  - 组织
status: seed
related:
  - "[[wiki/实体/Claude Code]]"
  - "[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计]]"
  - "[[wiki/语雀/claude-code/Claude Code学习笔记]]"
  - "[[wiki/语雀/claude-code/Harness Engineering（驾驭工程）]]"
sources:
  - ".raw/AI相关学习资料/Anthropic源代码控制系统重设计.md"
---

# Anthropic

**一句话结论：Anthropic 是 Claude 系列模型与 Claude Code 的官方开发商，也是「AI 产出暴增倒逼基础设施换根假设」这一判断最完整的公开实证者。**

## 是什么

Anthropic 是一家 AI 公司，对外提供 Claude 系列模型与终端编码 Agent [[wiki/实体/Claude Code|Claude Code]]，对内则要在自家 monorepo 上承接 Claude 带来的代码产出。

它在本库中的意义不在于「又一家模型厂商」，而在于它把**瓶颈转移**讲成了可核对的工程叙事：当写代码不再稀缺，被人类规模假设绑定的源代码控制、构建与 CI 就成了新瓶颈，于是它选择重造而非打补丁。

这条线索的两端——产品侧（Claude Code 的上下文分层与 SKILL 体系）与基础设施侧（Scion / Antique）——在本库分别有独立页面承载。

## 关键事实

| 项目 | 内容 |
|---|---|
| 身份 | Claude 系列模型、Claude Code 的官方出品方 |
| 代表工程博客 | 《Redesigning source control at Anthropic》，2026-10-13 |
| 自研基础设施 | Scion（版本控制）+ Antique（代码审查）+ 代码搜索 + IAM，**7 人 5 个月**建成并完成迁移 |
| 规模数据 | monorepo 日合并量 2,500 → **30,000+ 次/天**（2026-05 → 2026-09）；每日约 **2,500 万次** CI 代码检出 |
| 仓库体量 | 主分支历史近 **100GB**，压缩后工作副本 **>25GB** |
| Skills 时间线 | 2025-10-16 推出 Skills 概念；2025-12-18 将其定义为 AI 开放标准 |

> 上述性能与规模数字均出自其工程博客自述，属于厂商公开口径。

## 在本库中的位置

- **组织实体**：本页是该组织在库内的唯一锚点，组织级事实只在此处汇总。
- **工程方法论来源**：[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic 源代码控制系统重设计（Scion）]] 是该案例的完整解读页，本页不复述其技术细节。
- **产品线入口**：[[wiki/实体/Claude Code|Claude Code]] 承载产品侧事实；其机制细节见 [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]]。
- **范式互证**：其「工程师几乎总是在告诉 Claude 不」与 [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] 的「人类掌舵，智能体执行」属同一主张的不同层表述。
- **横向参照**：在 [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] 中，Claude Code 被定位为「能力参照系」。

## 关联

- [[wiki/实体/Claude Code|Claude Code]] — 其官方终端编码 Agent 产品
- [[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic 源代码控制系统重设计（Scion）]] — 基础设施重构案例精读
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]] — CLAUDE.md / MEMORY.md / Skills / Plugins 分层拆解
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] — 「harness 才是可复用资产」的同一判断

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Claude Code|Claude Code]] — 同目录知识群
- [[wiki/实体/DeepSeek|DeepSeek]] — 标签关联：组织
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — Claude Code主题关联
- [[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic源代码控制系统重设计]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code学习笔记]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] — Claude Code主题关联
- [[wiki/实体/Faiss|Faiss]] — 同目录知识群
- [[wiki/实体/Cloudflare|Cloudflare]] — 标签关联：组织
<!-- AUTO-LINK-INDEX:END -->
