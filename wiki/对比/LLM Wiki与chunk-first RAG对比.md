---
type: comparison
title: "LLM Wiki 与 chunk-first RAG 对比"
created: 2026-09-23
updated: 2026-09-23
subjects:
  - "[[wiki/概念/wiki一词与Wiki知识库]]"
  - "[[wiki/来源/LLM Wiki模式]]"
dimensions:
  - 状态
  - 交叉引用
  - 矛盾标记
  - 知识是否累积
  - 单次成本
  - 适用规模
verdict: "个人知识库与团队研究上下文选 LLM Wiki（换取持久综合）；百万级 tokens 且语料高频变化选 RAG。"
tags:
  - 对比
  - LLM
  - 知识库
  - RAG
status: seed
related:
  - "[[wiki/概念/wiki一词与Wiki知识库]]"
  - "[[wiki/来源/LLM Wiki模式]]"
sources:
  - ".raw/笔记/2026-09-23_wiki一词与Wiki知识库.md"
---

# LLM Wiki 与 chunk-first RAG 对比

## 一句话结论

**LLM Wiki 维护一个持久的综合工件；chunk-first RAG 每次查询都从原始文档重新检索、重新综合。** 前者让知识复利，后者不累积。

## 对比表

| 维度 | chunk-first RAG | LLM Wiki |
|---|---|---|
| **状态** | 每次查询重新检索原始 chunk | 维护一个持久综合工件 |
| **交叉引用** | 查询时临时拼接 | 已预先建好 |
| **矛盾标记** | 不标记 | 已预先标记（`> [!contradiction]`） |
| **知识是否累积** | 否（同一问题重复做功） | 是（知识像利息一样复合增长） |
| **单次摄入成本** | 低（存文件 + 建向量索引） | 高（一次触碰 10–15 个页面） |
| **单次查询速度** | 依赖检索质量 | 更快（索引 + 已综合页面） |
| **适用规模** | 百万级 tokens、语料高频变化 | 约 50K–100K tokens 以内 |
| **数据归属** | 常落在服务商系统内 | 本地 markdown，文件优于应用 |

## 典型场景选型

| 场景 | 更优选择 |
|---|---|
| 个人知识库、第二大脳 | **LLM Wiki** |
| 小团队共享研究上下文 | **LLM Wiki** |
| 语料每小时变化的大规模检索 | **RAG** |
| 需要显式、可导航、无隐藏 embedding 的知识产物 | **LLM Wiki** |

## LLM Wiki 的代价

- **摄入更重**：一份来源需要更新多个页面
- **schema 必须持续维护**：`WIKI.md` / `CLAUDE.md` 需要人和 AI 共同演进
- **lint 不可省**：漏掉矛盾会逐层累积

## 辨认特征

判断一个系统属于哪一类，看三点：

1. 问同一个问题两次，是否**做两遍功**？——是则偏 RAG
2. 交叉引用是**预先存在**还是**查询时拼**？
3. 好的回答是否有**归宿**（写回知识库）？——无归宿则不产生复利

## 对本项目/学习的价值

- **AI 测试迁移点**：这组差异可映射为 AI 产品评测的指标设计问题——**评测对象究竟是「检索结果」还是「维护后的知识产物」**。
- 本 vault 属 LLM Wiki 一侧，其「问答归档」环节（本页同批建立）正是复利机制的关键实现。

## 🔗 关联

- [[wiki/概念/wiki一词与Wiki知识库]] — 概念详解
- [[wiki/来源/LLM Wiki模式]] — 模式原始出处
- [[wiki/问答/2026-09-23_wiki一词与Wiki知识库]] — 相关问答

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/概念/wiki一词与Wiki知识库|wiki一词与Wiki知识库]] — Claude Code主题关联
- [[wiki/来源/LLM Wiki模式|LLM Wiki模式]] — 标签关联：LLM
- [[wiki/问答/2026-09-23_wiki一词与Wiki知识库|2026-09-23_wiki一词与Wiki知识库]] — Claude Code主题关联
- [[wiki/概念/RAG|RAG]] — 标签关联：RAG
- [[wiki/笔记/2026-09-23_wiki一词与Wiki知识库|2026-09-23_wiki一词与Wiki知识库]] — Claude Code主题关联
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点|AI产品测试进阶路线与面试考点]] — 标签关联：RAG
- [[wiki/AI相关学习资料/WeKnora项目调研与E9结合方案|WeKnora项目调研与E9结合方案]] — 标签关联：RAG
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
