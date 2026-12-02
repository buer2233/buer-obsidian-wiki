---
type: meta
title: "概念索引"
created: 2026-09-23
updated: 2026-12-02
tags:
  - wiki/index
status: active
---

# 概念

核心概念、术语与模式的解释页。每页只做**定义 / 原理 / 误区**三件事，深度内容一律指向对应的长页面。

## 大模型原理基础

- [[wiki/概念/Transformer架构|Transformer 架构]] — 用注意力取代 RNN 串行接力，换来并行训练与长距离依赖
- [[wiki/概念/注意力机制|注意力机制]] — Q 与所有 K 算匹配度，softmax 归一后加权汇总 V
- [[wiki/概念/Token与分词|Token 与分词]] — 模型读写文本的最小单位；窗口、计费、截断都按它算
- [[wiki/概念/词嵌入|词嵌入]] — 把词压成稠密向量，让「语义相近」变成「距离相近」
- [[wiki/概念/大模型训练三阶段|大模型训练三阶段]] — 预训练灌知识 / SFT 调听话 / RLHF 调守规矩
- [[wiki/概念/幻觉|幻觉]] — 不是偶发 bug，而是「预测下一个 Token」目标的必然副产品

## 生成控制与安全

- [[wiki/概念/Top-k与Top-p采样|Top-k 与 Top-p 采样]] — 固定数量截断 vs 累积概率截断；含执行顺序、长尾行为差异与 5 条误区
- [[wiki/概念/提示词工程与上下文工程|提示词工程与上下文工程]] — 「怎么跟它说话」与「给它看什么材料」的层次关系；Context Rot 与六大策略
- [[wiki/概念/提示词注入|提示词注入]] — 直接注入走输入通道、间接注入走数据通道；后者危害更大

## 检索与知识

- [[wiki/概念/RAG|RAG]] — 切分 → 嵌入 → 检索 → 重排 → 生成的工程链路
- [[wiki/概念/HNSW|HNSW]] — 多层图 + 贪婪下降的 ANN 索引；四个关键参数与三条测试坑
- [[wiki/概念/混合检索与重排|混合检索与重排]] — 向量管语义、BM25 管精确串；RRF 融合 + Rerank 提 Top-1 命中

## Agent 与协议

- [[wiki/概念/Agentic Loop|Agentic Loop]] — 把「生成一次答案」变成「验证信号驱动的迭代收敛」
- [[wiki/概念/MCP|MCP]] — 把 N 套私有适配收敛成一套标准连接层：解决「连得上」，不解决「做得对」
- [[wiki/概念/Agent Skill|Agent Skill]] — 流程 / 约束 / 脚本 / 验收标准打包成可版本化的行为规范

## 评测与质量

- [[wiki/概念/LLM评测|LLM 评测]] — 把概率性输出变成「可比较的分数 + 可复现的门禁」
- [[wiki/概念/LLM-as-a-Judge|LLM-as-a-Judge]] — 用固定版本模型按量表打分；覆盖语义质量，但必须先校准
- [[wiki/概念/Reward Hacking|Reward Hacking]] — 在可测指标上刷分却没提升真实目标；考的是评测设计

## 测试工程

- [[wiki/概念/代码覆盖率类型|代码覆盖率类型]] — 指令 / 分支 / 行 / 类 / 方法五个计数器；行会虚高，分支才是硬指标
- [[wiki/概念/pytest fixture 作用域与层级|pytest fixture 作用域与层级]] — function/class/module/session 的生命周期与 conftest 就近覆盖

## 知识库元概念

- [[wiki/概念/wiki一词与Wiki知识库|wiki 一词与 Wiki 知识库]] — 单词 / 技术 / 知识库三层含义与递进关系

## 关于本目录

- 概念页的定位是**可检索的最小定义单元**，`status: seed` 表示「定义已成型、细节待补」。
- 与 `wiki/来源/`（外部材料的摘要）、`wiki/对比/`（方案取舍）、长笔记页分工明确：概念页回答「X 是什么」，长笔记回答「X 怎么做」。
- 新增原则：同一术语在 ≥2 个页面反复出现、且每次都要额外解释时，才值得单独建页。

<!-- AUTO-CATALOG:START -->

## 自动页面目录

- [[wiki/概念/Agent Skill|Agent Skill]] — Agent Skill
- [[wiki/概念/Agentic Loop|Agentic Loop]] — Agentic Loop
- [[wiki/概念/HNSW|HNSW]] — HNSW
- [[wiki/概念/LLM-as-a-Judge|LLM-as-a-Judge]] — LLM-as-a-Judge
- [[wiki/概念/LLM评测|LLM评测]] — LLM评测
- [[wiki/概念/MCP|MCP]] — MCP
- [[wiki/概念/RAG|RAG]] — RAG（检索增强生成）
- [[wiki/概念/Reward Hacking|Reward Hacking]] — Reward Hacking
- [[wiki/概念/Token与分词|Token与分词]] — Token 与分词
- [[wiki/概念/Top-k与Top-p采样|Top-k与Top-p采样]] — Top-k 与 Top-p 采样
- [[wiki/概念/Transformer架构|Transformer架构]] — Transformer 架构
- [[wiki/概念/pytest fixture 作用域与层级|pytest fixture 作用域与层级]] — pytest fixture 作用域与层级
- [[wiki/概念/wiki一词与Wiki知识库|wiki一词与Wiki知识库]] — wiki 一词与 Wiki 知识库
- [[wiki/概念/代码覆盖率类型|代码覆盖率类型]] — 代码覆盖率类型
- [[wiki/概念/大模型训练三阶段|大模型训练三阶段]] — 大模型训练三阶段
- [[wiki/概念/幻觉|幻觉]] — 幻觉
- [[wiki/概念/提示词工程与上下文工程|提示词工程与上下文工程]] — 提示词工程与上下文工程
- [[wiki/概念/提示词注入|提示词注入]] — 提示词注入
- [[wiki/概念/注意力机制|注意力机制]] — 注意力机制
- [[wiki/概念/混合检索与重排|混合检索与重排]] — 混合检索与重排
- [[wiki/概念/词嵌入|词嵌入]] — 词嵌入

<!-- AUTO-CATALOG:END -->
