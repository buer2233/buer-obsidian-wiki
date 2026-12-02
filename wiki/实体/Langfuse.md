---
type: entity
title: "Langfuse"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "开源 LLM 可观测与评测平台"
first_mentioned: "[[wiki/AI相关学习资料/Langfuse开源LLM可观测平台学习资料|Langfuse 开源 LLM 可观测平台学习资料]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/AI相关学习资料/Langfuse开源LLM可观测平台学习资料|Langfuse 开源 LLM 可观测平台学习资料]]"
  - "[[wiki/软件测试学习资料/10_RAG测试必背学习资料|RAG 测试必背]]"
  - "[[wiki/实体/browser-use|browser-use]]"
sources:
  - ".raw/AI相关学习资料/Langfuse开源LLM可观测平台学习资料.md"
---

# Langfuse

**一句话结论：Langfuse 是给「不确定输出」的 AI 软件做追踪、评测与提示词管理的开源基础设施，核心 MIT 许可、OpenTelemetry 底座、可自托管。**

## 是什么

它是「LLM 版的可观测 + 评测平台」：传统 APM 只回答服务活没活、慢不慢，Langfuse 回答模型这一步输出了什么、花了多少 token、质量够不够、改一版提示词后有没有变差。

能力由四块拼成——**追踪后端**（记录每次模型/工具调用与检索步骤的 IO、耗时、token、成本）、**评测平台**（数据集跑批量实验并打分）、**提示词仓库**（版本化、标签、灰度）、以及 beta 的 AI 网关；底座是 OpenTelemetry，可自托管。

它的价值不在「多一个工具」，而在把 AI 质量变成**可断言的数据**：Trace 视图对应 Allure，Dataset + Experiment + Score 对应质量门禁，SDK 埋点对应 pytest。

## 关键事实

| 项目 | 内容 |
|---|---|
| 许可证 | 核心 **MIT**；Organization Creators、Instance Management API、UI Customization 等企业功能走 EE |
| 社区规模（2026-12-01 官方口径） | GitHub Star **37,622**；50,000+ 家公司使用，含 21/50 家财富 50 强 |
| 成立与归属 | 2023 年成立（YC W23，柏林 + 旧金山）；**2026 年 1 月被 ClickHouse 收购** |
| 技术底座 | OpenTelemetry（OTLP 上报）；追踪数据存 ClickHouse，事务数据存 PostgreSQL |
| 自托管部署 | Docker Compose **7 个服务**（web + worker + PostgreSQL + ClickHouse + Redis + S3/MinIO + 可选网关），参考规格 4 核 / 16 GiB / 100 GiB |
| 三档部署 | langfuse-lite（单进程 + SQLite，仅验证 SDK）/ Docker Compose（单机全栈）/ Langfuse Cloud（托管） |
| 版本口径 | 服务端 v4.x（trace 级 IO 弃用）与 Python SDK v5 需分别标注，源文本处存在混用 |

## 在本库中的位置

- **工具层**：为 AI 接口自动化提供「可回看的证据层」，把每条历史失败用例的模型调用次数、IO、token、成本、失败步骤变成可检索记录。
- **评测层**：用结构断言 + 格式断言 + LLM 裁判 + 人工抽检做四层门禁；关键设计是「均值不降 ≠ 没劣化」，单条劣化必须单独检测。
- **架构范本**：Web/Worker 分离、原始事件先落 S3 再入库、队列只传引用、热点读缓存、ClickHouse 宽表预聚合——五个可迁移到测试平台的设计模式。

深度内容（七对象模型、写入路径、评测纪律、成本换算、落地四周排期）见主笔记，本页不复述。

## 关联

- [[wiki/AI相关学习资料/Langfuse开源LLM可观测平台学习资料|Langfuse 开源 LLM 可观测平台学习资料]] — 完整学习资料：概念模型、架构、部署、选型与面试考点
- [[wiki/软件测试学习资料/10_RAG测试必背学习资料|RAG 测试必背]] — RAG 场景评测指标，对应 observation 分层打点
- [[wiki/实体/browser-use|browser-use]] — AI 浏览器 Agent，其动作轨迹可接入 Langfuse 做 trace 观测
- [[wiki/AI相关学习资料/index|AI 相关学习资料索引]] — 本目录全部笔记入口

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/browser-use|browser-use]] — 标签关联：产品
- [[wiki/AI相关学习资料/Langfuse开源LLM可观测平台学习资料|Langfuse开源LLM可观测平台学习资料]] — UI自动化主题关联
- [[wiki/个人信息/个人档案|个人档案]] — UI自动化主题关联
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/Playwright|Playwright]] — 标签关联：产品
- [[wiki/软件测试学习资料/10_RAG测试必背学习资料|10_RAG测试必背学习资料]] — 个人信息主题关联
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — UI自动化主题关联
- [[wiki/个人信息/邓万鹏-AI自动化测试|邓万鹏-AI自动化测试]] — UI自动化主题关联
<!-- AUTO-LINK-INDEX:END -->
