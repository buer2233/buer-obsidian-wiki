---
type: entity
title: "OMP"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "把 IDE 能力内置、Windows 原生的多提供商编码 Agent"
first_mentioned: "[[wiki/AI相关学习资料/OMP使用手册]]"
tags:
  - 实体
  - 产品
  - AI编码Agent
  - 开源
status: seed
related:
  - "[[wiki/AI相关学习资料/OMP使用手册]]"
  - "[[wiki/AI相关学习资料/OMP的设计经验]]"
  - "[[wiki/实体/Pi|Pi]]"
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
  - "[[wiki/语雀/claude-code/Harness Engineering（驾驭工程）]]"
sources:
  - ".raw/AI相关学习资料/pi/OMP使用手册.md"
  - ".raw/AI相关学习资料/pi/OMP的设计经验.md"
---

# OMP

**一句话结论：OMP（Oh My Pi）是基于 Pi fork 演化的「把 IDE 能力内置进来」的编码 Agent——以约 8 万行 Rust 原生核心、LSP/DAP 真实接入与 60+ 模型中立，把「编码优先、开箱即用、Windows 原生」做到极致。**

## 是什么

OMP 全称 **Oh My Pi**，命令名 `omp`，口号 *"A coding agent with the IDE wired in"*。它基于 Pi 项目 fork 演化，定位为「编码优先、开箱即用、Windows 原生（无需 WSL）」的 Agent 终端。

与只给 4 个工具的极简 Pi 不同，OMP 走的是「把 IDE 能力内置」的路线：LSP 接入每一次写入、DAP 驱动真实调试器、31 个内置工具、可继承 8 种同类工具的既有配置。它同时是**多提供商中立**的——可接 60+ 家模型服务，而非绑定单一厂商。

它在本库里的价值有两层：一是**可用的工具**（`omp` 直接干活），二是**设计范本**——其 README 用大段篇幅讲「为什么这样设计」，`AGENTS.md` 更用整整一章定义「什么是好测试、什么是坏测试」，几乎是一份可直接引用的测试代码评审清单。

## 关键事实

| 项目 | 内容 |
|---|---|
| 全称 / 命令 | **Oh My Pi** / `omp` |
| 仓库 / 许可 | github.com/can1357/oh-my-pi，MIT，官网 omp.sh（v18.x） |
| 技术栈 | TypeScript + Rust 原生核心（约 80k 行，6 个 crate） |
| 定位 | 把 IDE 能力内置的编码 Agent，**Windows 原生、无需 WSL** |
| 模型支持 | **60+ 提供商**（Anthropic / OpenAI / Gemini / DeepSeek / Kimi / 智谱 / Ollama 等） |
| 内置能力 | **31 个工具**、14 个 LSP 操作、28 个 DAP 调试操作（lldb / dlv / debugpy） |
| 上游 | 基于 **Pi** 项目 fork 演化 |

## 在本库中的位置

- **[[wiki/AI相关学习资料/OMP使用手册|OMP 使用手册]]** — 安装、四大运行入口、CLI 参数、模型角色、31 个工具与 SDET 用法。
- **[[wiki/AI相关学习资料/OMP的设计经验|OMP 的设计经验]]** — 从 README 与 `AGENTS.md` 提炼的 AI 编程、Agent 架构与测试质量工程经验。
- 上游为 **[[wiki/实体/Pi|Pi]]**：OMP 由 Pi fork 演化，两者在「极简 vs 内置」上形成对照——Pi 适合「研究 Agent 怎么被构造、怎么被测」，OMP 适合「直接拿来干活」。
- 在 [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] 的选型矩阵中，OMP 属于「多提供商中立 + IDE 内置」一档；其测试哲学与 [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering]] 的护栏思路互为印证。

## 关联

- [[wiki/AI相关学习资料/OMP使用手册|OMP 使用手册]] — 安装、CLI、工具与配置参考
- [[wiki/AI相关学习资料/OMP的设计经验|OMP 的设计经验]] — 设计决策与测试质量工程
- [[wiki/实体/Pi|Pi]] — OMP 的上游项目
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — 选型矩阵
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering]] — Agent 设计原则与护栏

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Pi|Pi]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/OMP使用手册|OMP使用手册]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/OMP的设计经验|OMP的设计经验]] — 标签关联：AI编码Agent
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — 标签关联：AI编码Agent
- [[wiki/实体/Playwright|Playwright]] — 标签关联：产品
- [[wiki/实体/browser-use|browser-use]] — 标签关联：产品
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/JaCoCo|JaCoCo]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
