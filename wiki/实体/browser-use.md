---
type: entity
title: "browser-use"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "LLM 驱动的浏览器 Agent 框架"
first_mentioned: "[[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|AI+UI 自动化 / browser-use 二次开发学习资料]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|browser-use 二次开发学习资料]]"
  - "[[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev 用于 UI 自动化测试可行性与工具横向对比]]"
  - "[[wiki/实体/Playwright|Playwright]]"
sources:
  - ".raw/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料.md"
  - ".raw/AI相关学习资料/jev/Jev用于UI自动化测试可行性分析与AI测试工具横向对比.md"
---

# browser-use

**一句话结论：browser-use 是把「LLM 决策」和「浏览器执行」拆开的 AI 浏览器 Agent 框架，LLM 负责规划动作，Playwright 负责真实点击与输入。**

## 是什么

它本质是一个**浏览器 Agent 循环**：用户用自然语言描述任务，系统观察页面（DOM/可交互元素树 + 截图），LLM 规划下一步动作，工具层调用 Playwright 执行点击、输入、等待、截图，再读取页面反馈继续循环，直到任务完成或触发步数上限。

关键点是它**不是把截图直接丢给大模型**：页面原始 DOM 信息量大、噪声多、token 高，框架会先抽取按钮、输入框、链接、文本、可见状态与层级关系，压缩成 Element Tree 或 DOM 摘要，再交给模型判断。

它不替代传统 UI 自动化，而是与之互补——稳定核心链路用确定性 Playwright 脚本，页面变化多、探索性的流程交给 Agent。

## 关键事实

| 项目 | 内容 |
|---|---|
| 许可证 | **MIT**（browser-use / jev-ultrafast 分支口径，2026-09-21 快照） |
| 语言生态 | **Python**（≥3.11） |
| 维护方 | browser-use（商业公司） |
| 社区规模 | Star ≈ **4,673**（2026-09-21 快照，非记忆值） |
| 执行引擎 | **Playwright**（Browser Harness 连接 Chrome），模型只做决策 |
| 页面表示 | 主仓为 DOM/元素树 + 视觉信息；**jev-ultrafast 分支为纯 DOM → 编号元素表，无截图** |
| 已知硬限 | shadow roots / frames / canvas / 文件上传不在 MVP；DOM 读取器未实现完整可访问名称算法；**250 元素截断（静默失明）** |
| 工程约束 | 需设最大步数、单步重试次数、总耗时与 token 成本上限，避免 Agent 无限循环 |

## 在本库中的位置

- **二次开发范式**：本库以「AI 浏览器 Agent + 测试工程化落地」讲它，二开重点是四块——多 LLM 接入（OpenAI / Claude / DeepSeek / 硅基流动 / 阿里云百炼）、低代码平台场景适配、执行日志与截图报告沉淀、Jenkins 与测试平台集成。
- **失败分类法**：动作失败后按「模型规划错 / 元素识别错 / 工具执行错 / 页面变更 / 环境问题」归类，再决定优化 Prompt、优化 Element Tree 还是回退确定性脚本。
- **风险控制**：网页内容视为不可信（防间接注入），高风险动作二次确认，使用测试账号与测试环境，最终必须用业务状态断言而非「AI 说完成了」。

完整的 Agent 循环讲解、面试话术与报告字段设计见 16 号笔记，本页不复述。

## 关联

- [[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|AI+UI 自动化 / browser-use 二次开发学习资料]] — 原理、二开表达、失败处理与面试模板
- [[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev 用于 UI 自动化测试可行性与工具横向对比]] — browser-use / jev-ultrafast 与 Midscene.js、Playwright MCP 的三方对比
- [[wiki/实体/Playwright|Playwright]] — browser-use 底层依赖的浏览器执行引擎
- [[wiki/软件测试学习资料/index|软件测试学习资料索引]] — 本目录全部笔记入口

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Playwright|Playwright]] — 标签关联：产品
- [[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|16_AI_UI自动化_browser-use二次开发学习资料]] — Claude Code主题关联
- [[wiki/实体/Langfuse|Langfuse]] — 标签关联：产品
- [[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev用于UI自动化测试可行性分析与AI测试工具横向对比]] — Claude Code主题关联
- [[wiki/个人信息/个人档案|个人档案]] — Claude Code主题关联
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/Jev|Jev]] — 标签关联：产品
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
