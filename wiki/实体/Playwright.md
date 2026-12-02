---
type: entity
title: "Playwright"
created: 2026-12-02
updated: 2026-12-02
entity_type: tool
role: "现代浏览器自动化框架"
first_mentioned: "[[wiki/软件测试学习资料/06_UI自动化必背学习资料|UI 自动化必背学习资料]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/软件测试学习资料/06_UI自动化必背学习资料|UI 自动化必背学习资料]]"
  - "[[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|browser-use 二次开发学习资料]]"
  - "[[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用 DSH]]"
  - "[[wiki/实体/browser-use|browser-use]]"
sources:
  - ".raw/软件测试学习资料/06_UI自动化必背学习资料.md"
  - ".raw/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料.md"
  - ".raw/AI相关学习资料/测试开发如何使用DSH.md"
---

# Playwright

**一句话结论：Playwright 是现代浏览器自动化框架，靠 Locator、自动等待（actionability checks）、可重试断言与 BrowserContext 隔离，把异步页面的 E2E 做得比传统 Selenium 更稳。**

## 是什么

它提供「驱动真实浏览器」的底层能力：定位元素、点击、输入、等待、截图、下载上传、多标签与上下文隔离。相较 Selenium，它的差异集中在四点——**内置自动等待**、**语义化 Locator**、**可重试断言 `expect`**、**BrowserContext 隔离**，因此对异步渲染、弹窗遮罩、字段联动较多的现代前端更友好。

它的定位是「确定性执行引擎」：AI Agent（如 browser-use、Playwright MCP）只负责决策，真正的点击与输入仍由 Playwright 完成。本库反复强调的工程口径是——**AI 生成 → 人工审查 → 沉淀为 Playwright 原生脚本入库**，Agent 交互式操作适合探索与冒烟，不替代回归资产。

## 关键事实

| 项目 | 内容 |
|---|---|
| 定位 | 现代浏览器自动化框架；内置自动等待、可重试断言、上下文隔离 |
| 语言生态 | 库内源文出现 **Python**（`playwright.sync_api`）与 **Node / TypeScript**（MCP、codegen 输出 TS）两种用法 |
| 自动等待（actionability） | `visible`、`stable`、`receives events`、`enabled`，输入类还要 `editable`；**receives events 最易漏**——元素不能被遮罩挡住 |
| Locator 特性 | 延迟定位、自动等待、可重试、可组合；推荐语义化定位 `get_by_role` / `get_by_label` / `get_by_test_id` |
| 浏览器引擎（Playwright MCP 口径） | Chromium / Firefox / WebKit / Edge |
| 调试与留证 | trace、video、screenshot；失败时优先看 trace 而非日志 |
| 许可（库内可核对部分） | **Playwright MCP** 为 Apache-2.0；Playwright 本体许可源文未标注 |
| 生态热度（2026-09-21） | `@playwright/mcp` 一周 npm 下载 **6,659,312**；Playwright MCP Star ≈36,131 |

## 在本库中的位置

- **等待策略基线**：核心原则是「等业务状态，不等固定时间」。自动等待只解决元素可操作，业务完成仍要用 `expect` 等「保存成功」提示、流程状态变化、目标表格行出现。
- **不稳定排查顺序**：定位是否稳定 → 是否等到业务状态 → 数据是否独立 → 环境是否稳定 → 是否有动画/遮罩/异步加载 → 失败是否有截图/trace/video/日志。
- **AI 工具的共同底座**：browser-use 用它执行动作，Playwright MCP 把浏览器能力暴露给 MCP 客户端，DSH 的语义定位器（`role=button|Save`）与其 `getByRole` 同源。
- **特殊场景**：iframe 用 `frame_locator`，弹窗用 `expect_popup`，上传用 `set_input_files`，下载用 `expect_download`。

actionability 检查细节、Selenium 对照表、PO 分层与面试话术见 06 号笔记，本页不复述。

## 关联

- [[wiki/软件测试学习资料/06_UI自动化必背学习资料|UI 自动化必背学习资料]] — 自动等待、Locator、PO 模式、iframe/上传下载与稳定性排查
- [[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|AI+UI 自动化 / browser-use 二次开发学习资料]] — Playwright 作为 LLM Agent 的执行层
- [[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用 DSH]] — 语义定位器与 Playwright 原生脚本入库口径
- [[wiki/实体/browser-use|browser-use]] — 以 Playwright 为执行引擎的浏览器 Agent 框架
- [[wiki/语雀/UI自动化测试/index|语雀 · UI 自动化测试]] — 移动端与日常问题记录，补充非 Web 场景

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/browser-use|browser-use]] — 标签关联：产品
- [[wiki/软件测试学习资料/16_AI_UI自动化_browser-use二次开发学习资料|16_AI_UI自动化_browser-use二次开发学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/测试开发如何使用DSH|测试开发如何使用DSH]] — Claude Code主题关联
- [[wiki/实体/Langfuse|Langfuse]] — 标签关联：产品
- [[wiki/软件测试学习资料/06_UI自动化必背学习资料|06_UI自动化必背学习资料]] — UI自动化主题关联
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/JaCoCo|JaCoCo]] — 标签关联：产品
- [[wiki/实体/Jev|Jev]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
