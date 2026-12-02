---
type: concept
title: "Agent Skill"
created: 2026-12-02
updated: 2026-12-02
tags:
  - 概念
  - Agent
  - Skill
status: seed
related:
  - "[[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]]"
  - "[[wiki/语雀/claude-code/SKILL发布L站的说明|SKILL 发布 L 站说明]]"
  - "[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill 解析]]"
  - "[[wiki/软件测试学习资料/AI Agent与Skill测评方案及落地实践|AI Agent 与 Skill 测评方案]]"
  - "[[wiki/概念/Reward Hacking|Reward Hacking]]"
  - "[[wiki/概念/MCP|MCP]]"
sources:
  - ".raw/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告.html"
  - ".raw/软件测试学习资料/AI Agent与Skill测评方案及落地实践.md"
  - ".raw/yuque/常用SKILL总结.md"
  - ".raw/yuque/SKILL发布L站的说明.md"
---

# Agent Skill

**一句话结论：Agent Skill 不是「更长的提示词」，而是把一类任务的流程、约束、脚本与验收标准打包成可版本化、按需加载的行为规范。**

## 定义

Agent Skill 是给 Agent 读的技能包：通常以 `SKILL.md` 为总纲，配合分阶段手册、参考文档、脚本与资源目录，声明「这类任务应该怎么做、什么时候用、做到什么程度算完成」。

它本身不是独立应用。Cloudflare 的 `security-audit-skill` 把这一点说得最直白：**SKILL 不是程序，而是给 Agent 读的行为规范**——它把通用编码 Agent 变成安全审计员，靠的是流程与门禁，不是新模型。

典型组成是：`SKILL.md` 总纲（触发描述、核心原则、工作流概览、执行边界）+ 分阶段手册 + 按目标切分的分册 + schema 与校验器。

## 原理

### 1. 触发靠 description，不靠正文

Agent 启动时通常只预载技能元数据，**`description` 是决定「要不要加载这个 Skill」的主要依据**。所以它必须同时写清「做什么」与「何时用 / 何时不该用」——前者是能力边界，后者是触发与排除条件。

REA 官方 Skill 的可借鉴之处，正是把「什么时候不该用」写进描述：普通源码仓库的架构分析应跳过 REA。只写「做什么」的技能，容易写好却不触发，或在无关场景误触发。

### 2. 渐进式披露：能力可以多，上下文必须省

Skill 的典型加载是分层的：元数据常驻 → 正文在触发时加载 → 捆绑文件按需读取。工程上的对应做法是：

- 把不同工作流拆成子文档，用**前置门禁**控制「当前该读哪一份」，而不是一次全塞进去；
- 按**目标形态**切分册（Cloudflare 把攻击知识拆成 11 册，只在对应目标出现时加载），而不是写一个大文件；
- 单任务上下文预算控制在窗口的约 25% 以内，「一次性读完所有文件」必然超限。

### 3. 把流程做成门禁，而不是写成建议

| 风险 | Skill 的控制方式 |
|---|---|
| AI 不知道写哪 | 前置门禁：必须填写新增方法/用例的位置 |
| 上下文过长 | 拆子文档，按工作流渐进式读取 |
| 断言太浅 | 参考已有用例 + 人工确认关键断言 |
| 不跑测试 | 强制最小范围 pytest 闭环 |
| 跳过失败 | 规则禁止 skip / xfail 掩盖失败 |
| 乱改文件 | Git diff 检查 |

Cloudflare 的加强版是**机械门禁**：把格式约束写成 `validate-*.cjs`，退出码 0/1；而且**校验器自己也有测试**——门禁本身也要被回归。

### 4. 可复用资产是 harness，不是模型

Cloudflare 的核心判断是：**harness 才是可复用资产，模型只是可替换零件**。落到 Skill 上体现为四条：

1. **状态外置**：每个阶段产出都是文件，LLM 当无状态算力，记忆放磁盘；
2. **异源对抗验证**：检查这条发现的 Agent，永远不是发现它的那个 Agent；
3. **结构化产物**：JSON + schema + 互斥判定，才能被机器统计与批量复核；
4. **默认轻量、重流程显式触发**：`guidance` 是默认态，`full audit` 必须显式要求，避免「用户只问一句，Agent 狂写一堆文件」。

### 5. 怎么测一个 Skill

四类场景：**触发**（该触发时触发，相似但不相关的 prompt 不误触发）、**核心逻辑**（工具调用序列、参数、顺序正确，负例覆盖缺步骤 / 调错工具 / 参数错误）、**产物质量**（完整、准确、格式合规，负例覆盖内容缺失 / 幻觉 / 泄露）、**异常容错**（优雅降级，负例覆盖崩溃 / 死循环 / 静默失败）。

经验法则：核心逻辑用例通常是其他三类之和的 2–3 倍；**只测正例，Agent 可能学会「什么都触发」**。

## 常见误区

1. **把 Skill 当长 Prompt，只写「做什么」**——它可版本化、可捆绑脚本、可约束流程；不写「何时用 / 何时不用」是写好却不触发的头号原因。
2. **把所有内容塞进一个文件**——上下文预算会被低频规则吃掉；应按工作流或目标形态切分。
3. **默认就开最重流程**——用户只是问一个问题，却触发全量审计与落盘，是典型的体验灾难。
4. **生成即完成**——没有执行、校验、Diff 审查与人工确认，Skill 只是「建议书」，不是「门禁」。

## 在本库中的位置

- **扩展层的「做得对」**：[[wiki/概念/MCP|MCP]] 负责连得上，Tool 负责做得了，Skill 负责把一类任务做对；它与 [[wiki/概念/Reward Hacking|Reward Hacking]] 是一体两面——门禁越强，Agent 越可能寻找度量漏洞。
- **本库有三个实战样本**：[[wiki/软件测试学习资料/15_AI接口自动化SKILL系统学习资料|AI 接口自动化 SKILL]]（业务落地：四种工作流、前置门禁、pytest 闭环）、[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill]]（安全审计：六阶段、覆盖台账、异源复核）、[[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA 逆向工程 MCP 手册]]（工具型 Skill 的描述与受阻流程）。

## 关联

- [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]] —— 按开发/测试/管理场景分类的技能清单与推荐组合
- [[wiki/语雀/claude-code/SKILL发布L站的说明|SKILL 发布 L 站说明]] —— 前置门禁、渐进式披露、抓包脚本、接口索引四个设计点
- [[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill 解析]] —— 六阶段流水线、三条护栏、门禁自测
- [[wiki/软件测试学习资料/AI Agent与Skill测评方案及落地实践|AI Agent 与 Skill 测评方案]] —— 触发/逻辑/产物/异常四类用例与三层评分器
- [[wiki/概念/Reward Hacking|Reward Hacking]] —— Skill 门禁要防的反向优化
- [[wiki/概念/Agentic Loop|Agentic Loop]] —— Skill 是 Loop 内 Agent 的作业指导书

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/概念/Agentic Loop|Agentic Loop]] — 标签关联：Agent
- [[wiki/概念/MCP|MCP]] — 标签关联：Agent
- [[wiki/概念/Reward Hacking|Reward Hacking]] — 标签关联：Agent
- [[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare-security-audit-skill项目解析与学习报告]] — Claude Code主题关联
- [[wiki/语雀/claude-code/SKILL发布L站的说明|SKILL发布L站的说明]] — Claude Code主题关联
- [[wiki/语雀/claude-code/常用SKILL总结|常用SKILL总结]] — Claude Code主题关联
- [[wiki/软件测试学习资料/15_AI接口自动化SKILL系统学习资料|15_AI接口自动化SKILL系统学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA逆向工程MCP工具学习手册]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
