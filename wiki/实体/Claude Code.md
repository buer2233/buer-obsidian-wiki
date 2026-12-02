---
type: entity
title: "Claude Code"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "Anthropic 的终端编码 Agent"
first_mentioned: "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/实体/Anthropic]]"
  - "[[wiki/语雀/claude-code/Claude Code学习笔记]]"
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告]]"
  - "[[wiki/语雀/claude-code/常用SKILL总结]]"
sources:
  - ".raw/AI相关学习资料/AI编码Agent五工具对比分析报告.md"
---

# Claude Code

**一句话结论：Claude Code 是 Anthropic 的闭源终端编码 Agent，其上下文分层（CLAUDE.md / MEMORY.md / SKILL.md / Hooks）是本库上下文工程讨论的主要参照物。**

## 是什么

Claude Code（下称 CC）是 Anthropic 官方出品的终端形态编码 Agent，定位是「开箱即用 + SKILL / Hooks 生态」的成品服务，而非可深度二次开发的框架。

它在五工具对比中被列为**能力参照系**：复杂任务规划、长上下文工程、工具调用稳定性普遍被认为是业界标杆，但闭源意味着无法读源码学习内部实现，也不支持像 Pi / DSH 那样做底座级改造。

本库对它的关注点集中在两处：一是**上下文如何被分层注入**（CLAUDE.md 只是 user-role message，并非 system prompt），二是 **SKILL 的渐进加载与上下文预算**。

## 关键事实

| 项目 | 内容 |
|---|---|
| 出品方 | Anthropic（官方），闭源，按订阅 / API 计费 |
| 形态 | 终端 Agent + 子代理 + GitHub Actions 集成 |
| 模型绑定 | 主推 Claude；支持任意 **Anthropic Messages API 兼容网关**（`ANTHROPIC_BASE_URL` + `ANTHROPIC_AUTH_TOKEN`） |
| 认证坑位 | `ANTHROPIC_API_KEY`（X-Api-Key）优先级**高于** `ANTHROPIC_AUTH_TOKEN`（Bearer），旧 key 会静默覆盖网关配置 |
| 上下文分层 | CLAUDE.md（11 种放置位置）/ MEMORY.md（启动加载前 200 行或 25KB）/ SKILL.md（按需）/ Rules / Hooks |
| SKILL 预算 | 默认只加载 name + description，技能清单约占上下文窗口 **1%**；单个 description 超 **250 字符**被截断 |
| 压缩保护 | compact 后创建 `invoked_skills` attachment，避免已调用 Skill 的正文随压缩丢失 |
| 生态时间线 | 2025-10-16 推出 Skills；2025-12-18 将其定义为 AI 开放标准 |

> 需要精确数字与源码位置（如 `src/utils/api.ts` 的 `prependUserContext`）时，直接看笔记页，本页只保留索引级事实。

## 在本库中的位置

- **产品实体**：本页是 CC 在库内的唯一锚点，厂商归属见 [[wiki/实体/Anthropic|Anthropic]]。
- **机制主解读**：[[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]] 承载 CLAUDE.md 11 位置、MEMORY.md 加载规则、Skills 参数与环境变量、Plugins 结构等细节。
- **横向定位**：在 [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] 中与 OMP / Pi / DSH / Codex 对照，结论是「当镜（能力参照）」，公司内网需经 Anthropic 兼容网关才合规。
- **SKILL 写法**：通用结构、触发词与渐进加载见 [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]]；重型流程的工程化范本见 [[wiki/实体/Cloudflare|Cloudflare]] 的 security-audit skill。
- **配套 SDK**：[[wiki/语雀/claude-code/Claude Agent SDK学习笔记|Claude Agent SDK 学习笔记]] 承接程序化调用一侧。

## 关联

- [[wiki/实体/Anthropic|Anthropic]] — 出品方
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]] — 上下文分层与 SKILL / Plugins 机制
- [[wiki/语雀/claude-code/Claude Agent SDK学习笔记|Claude Agent SDK 学习笔记]] — 程序化接入
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — 五工具横向选型
- [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]] — SKILL 通用写法
- [[wiki/实体/Codex|Codex]] — 同为厂商成品 Agent 的对照项

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Codex|Codex]] — 标签关联：产品
- [[wiki/实体/Anthropic|Anthropic]] — 同目录知识群
- [[wiki/实体/Cloudflare|Cloudflare]] — 同目录知识群
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Claude Agent SDK学习笔记|Claude Agent SDK学习笔记]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code学习笔记]] — Claude Code主题关联
- [[wiki/语雀/claude-code/常用SKILL总结|常用SKILL总结]] — Claude Code主题关联
- [[wiki/实体/OMP|OMP]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
