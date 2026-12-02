---
type: entity
title: "DeepSeek"
created: 2026-12-02
updated: 2026-12-02
entity_type: organization
role: "DeepSeek 模型及开源推理框架 DeepInfer 的研发方"
first_mentioned: "[[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值]]"
tags:
  - 实体
  - 组织
  - 大模型
  - 推理框架
status: seed
related:
  - "[[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值]]"
  - "[[wiki/AI相关学习资料/大模型核心原理]]"
  - "[[wiki/AI相关学习资料/测试开发如何使用DSH]]"
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
sources:
  - ".raw/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值.html"
---

# DeepSeek

**一句话结论：DeepSeek 是把「模型 + 推理框架」一起开源的大模型公司，其 DeepInfer 框架以单集群日均 155 万亿 token 的生产规模，成为 AI 测试最扎实的「靶场」与「教材」。**

## 是什么

DeepSeek 是一家研发大模型的公司，对外既提供 API 服务，也以开源形式放出底层推理框架 DeepInfer。DeepInfer 是支撑其生产 LLM 服务的高性能推理框架的开源版本，单集群日均服务规模达 155 万亿 token。

它在本库里的意义不在「多一个模型」，而在于推理引擎同时承担两个角色：既是**最高难度的被测系统（SUT）**，又是**业界顶级的测试工程范本**——前者让你理解 TTFT、并发、缓存命中率的物理来源，后者给出黄金基线、pytest marker 分级等可直接迁移的手法。

## 关键事实

| 项目 | 内容 |
|---|---|
| 定位 | 研发 DeepSeek 系列大模型，并提供 API 服务与开源推理框架 |
| 代表模型 | **DeepSeek-V4.1-Flash**（DeepInfer 唯一支持的模型，默认 checkpoint `DeepSeek-V4.1-Flash-1017`） |
| 开源推理框架 | **DeepInfer**（Apache-2.0，Python 3.12，2026-10-16 建仓） |
| 生产规模 | 单集群日均服务 **155 万亿 token** |
| 已开源算子库 | FlashMLA / DeepGEMM / DeepEP / DeepSelect，另有自研 TileLang kernel |
| 技术血缘 | 最初主要构建于 vLLM 之上，借鉴 SGLang 与 TensorRT-LLM |

## 在本库中的位置

- **[[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值|DeepInfer 推理框架深度分析与 AI 测试价值]]** 是 DeepSeek 在本库的主舞台：DeepSeek 作为该框架的研发方出现，E/P/D 三层解耦、DSpark 投机解码、155 万亿 token/日等事实均出自此页。
- 作为「模型 + 推理」层的上游，为 [[wiki/AI相关学习资料/大模型核心原理|大模型核心原理]] 中的 Prefill/Decode、KV cache、MoE 提供真实落地参照。
- DeepSeek 同时是编码 Agent **DeepSeek Harness（dsh）** 的出品方，出现在 [[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用 DSH]] 与 [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] 中。

## 关联

- [[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值|DeepInfer 推理框架深度分析与 AI 测试价值]] — 本实体的核心素材与深度解读
- [[wiki/AI相关学习资料/大模型核心原理|大模型核心原理]] — Prefill/Decode、KV cache、MoE 前置知识
- [[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用 DSH]] — DeepSeek 出品编码 Agent 的使用方法
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — dsh 与同类工具的横向定位

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用DSH]] — Claude Code主题关联
- [[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值|DeepInfer推理框架深度分析与AI测试价值]] — 标签关联：推理框架
- [[wiki/AI相关学习资料/大模型核心原理|大模型核心原理]] — 标签关联：大模型
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — Claude Code主题关联
- [[wiki/实体/Faiss|Faiss]] — 同目录知识群
- [[wiki/实体/Anthropic|Anthropic]] — 标签关联：组织
- [[wiki/实体/腾讯朱雀实验室|腾讯朱雀实验室]] — 标签关联：组织
- [[wiki/实体/Claude Code|Claude Code]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
