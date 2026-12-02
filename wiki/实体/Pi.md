---
type: entity
title: "Pi"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "Armin Ronacher 主导的极简终端编码 Agent"
first_mentioned: "[[wiki/AI相关学习资料/Pi与AI编程Agent对比分析]]"
tags:
  - 实体
  - 产品
  - AI编码Agent
  - 开源
status: seed
related:
  - "[[wiki/AI相关学习资料/Pi与AI编程Agent对比分析]]"
  - "[[wiki/AI相关学习资料/Pi的AI设计经验]]"
  - "[[wiki/AI相关学习资料/Pi源码精读顺序清单]]"
  - "[[wiki/AI相关学习资料/OMP使用手册]]"
  - "[[wiki/实体/OMP|OMP]]"
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
sources:
  - ".raw/AI相关学习资料/pi/Pi与AI编程Agent对比分析.html"
  - ".raw/AI相关学习资料/pi/Pi的AI设计经验.md"
  - ".raw/AI相关学习资料/pi/Pi源码精读顺序清单.html"
---

# Pi

**一句话结论：Pi 是 Flask 作者 Armin Ronacher 主导的极简 coding harness——核心只给 4 个工具、刻意留白，却凭 JSON/RPC/SDK 三种可编程模式与官方 evals 评测框架，成为 SDET 研究「Agent 怎么被构造、怎么被测」的最佳样本。**

## 是什么

Pi 是一个运行在终端里的「minimal terminal coding harness」（极简编码 Agent），作者是 Flask 作者 Armin Ronacher（mitsuhiko），以 MIT 协议开源。它的核心理念是 *"Adapt pi to your workflows, not the other way around."*——让工具适配你的工作流，而不是反过来。

它故意把核心做小：默认只给模型 `read` / `write` / `edit` / `bash` 四个工具，**不内置**子代理、plan mode、权限系统与容器化；能力靠 Extension / Skill / Prompt Template / Theme / Package 五层扩展补齐。对测试工程师而言，这种「能力留白」不是缺点，而是可编程、可断言、可被脚本驱动的测试机会。

## 关键事实

| 项目 | 内容 |
|---|---|
| 作者 | **Armin Ronacher**（Flask 作者，mitsuhiko） |
| 定位 | minimal terminal coding harness（极简编码 Agent） |
| 开源 | ✅ MIT，github.com/earendil-works/pi |
| 核心工具 | 默认仅 `read` / `write` / `edit` / `bash` 四个 |
| 运行模式 | Interactive / Print·JSON / RPC / SDK 四种（后三种可被脚本与 CI 驱动） |
| 架构 | npm workspaces，**9 个包**，其中 `evals` 为官方评测框架 |
| 首次发布 | 2025.08 |

## 在本库中的位置

Pi 是本库「AI 编码 Agent」主题里素材最完整的一个实体，三篇长页从不同角度切入：

- **[[wiki/AI相关学习资料/Pi与AI编程Agent对比分析|Pi 与 AI 编程 Agent 对比分析]]** — 以「可测性四维」对比 Pi / Claude Code / Codex / dsh，给出 Pi 的定位与选型结论。
- **[[wiki/AI相关学习资料/Pi的AI设计经验|Pi 的 AI 设计经验]]** — 提炼 AGENTS.md 规则、faux provider、`evals` 框架与安全护栏等可迁移设计。
- **[[wiki/AI相关学习资料/Pi源码精读顺序清单|Pi 源码精读顺序清单]]** — L0–L9 的分层阅读路线。

Pi 也是 **OMP** 的上游项目——[[wiki/实体/OMP|OMP]] 即基于 Pi fork 演化而来。

## 关联

- [[wiki/AI相关学习资料/Pi与AI编程Agent对比分析|Pi 与 AI 编程 Agent 对比分析]] — 可测性四维分析与横向对比
- [[wiki/AI相关学习资料/Pi的AI设计经验|Pi 的 AI 设计经验]] — faux provider、evals 框架、安全护栏
- [[wiki/AI相关学习资料/Pi源码精读顺序清单|Pi 源码精读顺序清单]] — L0–L9 阅读路线
- [[wiki/实体/OMP|OMP]] — 基于 Pi fork 演化的下游产品
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — 更大范围的选型矩阵

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/OMP|OMP]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/Pi与AI编程Agent对比分析|Pi与AI编程Agent对比分析]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/Pi源码精读顺序清单|Pi源码精读顺序清单]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/Pi的AI设计经验|Pi的AI设计经验]] — 标签关联：AI编码Agent
- [[wiki/实体/Claude Code|Claude Code]] — 标签关联：产品
- [[wiki/实体/Codex|Codex]] — 标签关联：产品
- [[wiki/AI相关学习资料/OMP使用手册|OMP使用手册]] — 标签关联：AI编码Agent
<!-- AUTO-LINK-INDEX:END -->
