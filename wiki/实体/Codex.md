---
type: entity
title: "Codex"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "OpenAI 的云端沙箱 + 本地 CLI 双形态编码 Agent"
first_mentioned: "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
  - "[[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避]]"
  - "[[wiki/Codex/工程经验/Git提交身份与GitHub贡献图]]"
  - "[[wiki/实体/Claude Code]]"
sources:
  - ".raw/AI相关学习资料/AI编码Agent五工具对比分析报告.md"
  - ".raw/Codex/工程经验/Git SSH Windows路径解析错误规避.md"
  - ".raw/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md"
---

# Codex

**一句话结论：Codex 是 OpenAI 官方的双形态编码 Agent——云端沙箱派单 + 本地轻 CLI，前者效率最高、后者才可能进公司内网。**

## 是什么

Codex 由 OpenAI 官方出品，形态上分两条腿：云端是**任务制沙箱**，一次派多个任务到隔离环境并行执行，不占本机资源；本地是**轻量 CLI**，可接自定义模型端点。

它最强的能力是 GitHub 深度集成——直接读仓库、提 PR、做代码审查，适合「派单式」工作流；最硬的限制也在云端：**公司代码上传到 OpenAI 云端即构成数据出境**，多数企业场景因此直接不可用。

因此本库的定位是「了解即可 / 能力参照」：关注其云端任务编排与 provider 自定义设计，把可借鉴思路移植到可控环境，而不是把它当生产主力。

## 关键事实

| 项目 | 内容 |
|---|---|
| 出品方 | OpenAI（官方） |
| 形态 | 云端沙箱任务制 + 本地 CLI 双形态 |
| 许可 | CLI 开源（**Apache 2.0**） |
| 模型绑定 | 主推 OpenAI 系；支持任意 **OpenAI chat completions 兼容端点** |
| 自定义 Provider | `~/.codex/config.toml` 的 `[model_providers.<name>]` 定义 `base_url` / `env_key` / `wire_api` |
| 命名限制 | 自定义 provider 名不可用保留名 `openai`、`ollama`、`lmstudio` |
| 实测可用后端 | DeepSeek / OpenRouter / Ollama / LM Studio / Azure / LiteLLM |
| 合规红线 | 🚫 云端模式数据出境；公司代码场景基本不可用 |

> 想用原生 Anthropic 协议的模型，需再经一层网关——Codex 只认 OpenAI 兼容 wire API。

## 在本库中的位置

- **产品实体**：本页是 Codex 在库内的唯一锚点；与 [[wiki/实体/Claude Code|Claude Code]] 构成「两家厂商成品 Agent」的对照线。
- **横向定位**：完整维度（可观测性 / 可控制性 / 可断言性 / 可隔离性 / 模型绑定 / 合规成本）见 [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]]，结论是「当镜」而非「当枪」。
- **工程经验目录**：本库把使用 Codex / Claude Code 过程中踩到的 Git 问题收在 `wiki/Codex/工程经验/`——链路问题看 [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows 路径解析错误规避]]，归属问题看 [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git 提交身份与 GitHub 贡献图]]。
- **迁移判断**：其 provider 自定义与云端任务制是「设计参考」，落地底座仍是 OMP / DSH（见五工具对比的推荐三件套）。

## 关联

- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — 五工具选型与合规判定
- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows 路径解析错误规避]] — 推送「连不上」时的排查
- [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git 提交身份与 GitHub 贡献图]] — 推送成功但不归属时的排查
- [[wiki/实体/Claude Code|Claude Code]] — 同为厂商成品 Agent 的对照项
- [[wiki/AI相关学习资料/OMP使用手册|OMP 使用手册]] — 可承接 Codex 配置迁移的本地主力工具（`--from-claude` 等导入路径）

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Claude Code|Claude Code]] — 标签关联：产品
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — Claude Code主题关联
- [[wiki/AI相关学习资料/OMP使用手册|OMP使用手册]] — Claude Code主题关联
- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows路径解析错误规避]] — Claude Code主题关联
- [[wiki/实体/DeepSeek|DeepSeek]] — 同目录知识群
- [[wiki/实体/OMP|OMP]] — 标签关联：产品
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/JaCoCo|JaCoCo]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
