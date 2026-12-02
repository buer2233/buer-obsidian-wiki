---
type: entity
title: "Cloudflare"
created: 2026-12-02
updated: 2026-12-02
entity_type: organization
role: "security-audit-skill 与漏洞漏斗 VDH 的出品方"
first_mentioned: "[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告]]"
tags:
  - 实体
  - 组织
status: seed
related:
  - "[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告]]"
  - "[[wiki/语雀/claude-code/常用SKILL总结]]"
  - "[[wiki/语雀/claude-code/Harness Engineering（驾驭工程）]]"
  - "[[wiki/实体/Claude Code]]"
sources:
  - ".raw/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告.html"
---

# Cloudflare

**一句话结论：Cloudflare 开源了 security-audit SKILL，把「AI 找漏洞」做成了可审计的流水线工程，其内部 VDH 是这套编排的工业级放大版。**

## 是什么

Cloudflare 是一家网络与安全基础设施公司，本库关注它的原因与安全业务本身关系不大，而在于它把**编码 Agent 的 SKILL** 当成了漏洞发现 harness 的载体。

它公开的 `cloudflare/security-audit-skill` 不是一个独立应用，而是一份给 Agent 读的行为规范：六阶段流水线、覆盖台账、异源对抗验证、零依赖校验器，四者合起来回答「AI 的结论凭什么可信」。

同样一套编排放大到内部就是 VDH（Vulnerability Discovery Harness）——后者才是真正体现规模与代价的部分。

## 关键事实

| 项目 | 内容 |
|---|---|
| 开源仓库 | `cloudflare/security-audit-skill`，MIT 许可（可商用 / 可改造） |
| 时间线 | 首次提交 2026-06-18，最近更新 2026-09-14（新增 guidance / full audit 双模式） |
| 技术栈 | Markdown 提示词 + Node.js 校验器（`.cjs`）+ 测试 fixture |
| 运行前提 | 支持并行子 Agent 的编码 Agent + Node.js + OS 级沙箱（Linux 系） |
| 内部系统 | VDH / VVS 漏洞漏斗，覆盖 **128 个仓库**，worker 池 **50–200** |
| 质量改进 | 初筛拒绝率 40% → **11%**；高完整性发现占比 35% → **58%**；生命周期候选项总量减少 ≈65% |
| 核心口径 | 单次运行只能发现多次运行合计约**一半**的缺陷；「让呈现在真人面前的未确认发现数量尽可能接近零」 |

> ⚠️ 口径提示：以上工业数字来自官方博文《Build your own vulnerability harness》，原文作者声明发布时已过时，且属隔离研究实验，不等于生产在网的真实漏洞统计。

## 在本库中的位置

- **组织实体**：本页只承担「Cloudflare 是谁、做了什么」的索引职责。
- **主解读页**：[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill 项目解析与学习报告]] 承载六阶段流水线、三类判定、护栏与踩坑清单，本页不复述。
- **SKILL 写法参照**：与 [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]] 互补——那边讲结构、触发词与渐进加载，这边讲重型流程如何被机械门禁约束。
- **概念互证**：其「harness 才是可复用资产，模型只是可替换零件」与 [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] 同源。
- **宿主能力**：SKILL 依赖可并行子 Agent 的编码 Agent，能力与可测性差异见 [[wiki/实体/Claude Code|Claude Code]] 及五工具对比页。

## 关联

- [[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill 项目解析与学习报告]] — 机制、指标与局限的完整解读
- [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]] — SKILL 的通用结构与渐进加载写法
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] — harness 作为可复用资产的同一判断
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比分析报告]] — 可作为 SKILL 宿主的编码 Agent 横向对照
- [[wiki/实体/Claude Code|Claude Code]] — 库内另一条「厂商 Agent 产品」实体线

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Claude Code|Claude Code]] — 同目录知识群
- [[wiki/语雀/claude-code/常用SKILL总结|常用SKILL总结]] — Claude Code主题关联
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — Claude Code主题关联
- [[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare-security-audit-skill项目解析与学习报告]] — Claude Code主题关联
- [[wiki/实体/browser-use|browser-use]] — 同目录知识群
- [[wiki/实体/腾讯朱雀实验室|腾讯朱雀实验室]] — 标签关联：组织
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] — Claude Code主题关联
- [[wiki/实体/Faiss|Faiss]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
