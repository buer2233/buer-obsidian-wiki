---
type: entity
title: "Andrej Karpathy"
created: 2026-12-02
updated: 2026-12-02
entity_type: person
role: "LLM Wiki 模式的提出者"
first_mentioned: "[[wiki/来源/LLM Wiki模式]]"
tags:
  - 实体
  - 人物
status: seed
related:
  - "[[wiki/来源/LLM Wiki模式]]"
  - "[[wiki/概念/wiki一词与Wiki知识库]]"
  - "[[wiki/对比/LLM Wiki与chunk-first RAG对比]]"
  - "[[wiki/语雀/claude-code/Claude Code学习笔记]]"
sources:
  - ".raw/claude-obsidian-ecosystem-research.md"
---

# Andrej Karpathy

**一句话结论：他提出的 LLM Wiki 模式（2026-04-04）把「知识库维护」交给 LLM，直接定义了本 vault 的组织方式。**

## 是什么

Andrej Karpathy 是 AI 领域研究者与工程师，本库记录他是因为一份单文件 GitHub gist——**LLM Wiki 模式**。

该 gist 被他称为「idea file」：只分享设计，不提供实现，由读者自己的 agent 去定制。它指出的问题是多数文档类 LLM 系统仍是 **chunk-first RAG**——每次查询都从零检索、从零综合，交叉引用不预建、矛盾不标记、综合不累积。

他的解法是把维护工作交给 LLM：新增来源时由 AI 整合并互链，查询时引用已存在，知识随每个来源复利增长。

本 vault 的 `WIKI.md` 明确声明基于该模式，因此他在库内是一个**结构性实体**——不是被讨论的对象，而是规则来源。

## 关键事实

| 项目 | 内容 |
|---|---|
| 身份 | AI 研究者 / 工程师 |
| 关键产出 | LLM Wiki 模式，2026-04-04 发布于 GitHub gist |
| 形式 | 「idea file」：只给设计，实现交给读者自己的 agent |
| 影响力 | 单文件 gist 获 **5,000+ stars / 5,000+ forks**，被视为 2026 年最具影响力的 agent memory 文档之一 |
| 三层架构 | 不可变原始来源 / LLM 维护的 wiki / schema 约定文件 |
| 三个操作 | **ingest**（摄入）、**query**（查询）、**lint**（健康检查） |
| 核心比喻 | 「Obsidian 是 IDE，LLM 是程序员，wiki 是代码库。」 |
| 生态衍生 | Google 形式化的 OKF（Open Knowledge Format）；Inkeep 的 OpenKnowledge（2026-06） |

> 补充：本库 [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]] 的「优秀的 CLAUDE.md 收集」一节，指向社区整理的 `andrej-karpathy-skills` 仓库——说明其规则写法在编码 Agent 圈同样被当作范本引用。

## 在本库中的位置

- **模式来源**：[[wiki/来源/LLM Wiki模式|LLM Wiki 模式]] 是 gist 的来源摘要页，也是本页 `first_mentioned` 的落点。
- **概念落点**：[[wiki/概念/wiki一词与Wiki知识库|wiki 一词与 Wiki 知识库]] 把「单词 → 技术 → 知识库」分层，并说明本 vault 属于 Karpathy 这一流派。
- **选型对照**：[[wiki/对比/LLM Wiki与chunk-first RAG对比|LLM Wiki 与 chunk-first RAG 对比]] 给出适用边界（约 50K–100K tokens 以内偏 Wiki，百万级高频变化偏 RAG）。
- **结构性影响**：本 vault 的 `WIKI.md`、`index.md`、`log.md`、`hot.md` 与 ingest/query/lint 三操作，均是该模式的本地实现。
- **与编码 Agent 的交集**：其 CLAUDE.md 风格被编码 Agent 使用者当作上下文工程范本，见 [[wiki/实体/Claude Code|Claude Code]]。

## 关联

- [[wiki/来源/LLM Wiki模式|LLM Wiki 模式]] — 模式原文摘要（三层架构 + 三操作）
- [[wiki/概念/wiki一词与Wiki知识库|wiki 一词与 Wiki 知识库]] — 概念分层与本 vault 定位
- [[wiki/对比/LLM Wiki与chunk-first RAG对比|LLM Wiki 与 chunk-first RAG 对比]] — 与 RAG 的取舍边界
- [[wiki/实体/Ward Cunningham|Ward Cunningham]] — wiki 一词的发明人，本模式的词源上游
- [[wiki/实体/Claude Code|Claude Code]] — 其规则写法在编码 Agent 中的引用现场

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Claude Code|Claude Code]] — 同目录知识群
- [[wiki/实体/Ward Cunningham|Ward Cunningham]] — 同目录知识群
- [[wiki/对比/LLM Wiki与chunk-first RAG对比|LLM Wiki与chunk-first RAG对比]] — Claude Code主题关联
- [[wiki/来源/LLM Wiki模式|LLM Wiki模式]] — Claude Code主题关联
- [[wiki/概念/wiki一词与Wiki知识库|wiki一词与Wiki知识库]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code学习笔记]] — Claude Code主题关联
- [[wiki/实体/Anthropic|Anthropic]] — 同目录知识群
- [[wiki/实体/Cloudflare|Cloudflare]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
