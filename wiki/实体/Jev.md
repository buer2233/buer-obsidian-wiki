---
type: entity
title: "Jev"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "TypeSafe 的 System One 决策模型，输出结构化判断而非文本"
first_mentioned: "[[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料]]"
tags:
  - 实体
  - 产品
  - 决策模型
  - AI测试
status: seed
related:
  - "[[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料]]"
  - "[[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比]]"
  - "[[wiki/AI相关学习资料/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)]]"
  - "[[wiki/AI相关学习资料/Graph Engineering从概念到测试落地]]"
  - "[[wiki/语雀/claude-code/Loop Engineering（循环工程）]]"
sources:
  - ".raw/AI相关学习资料/jev/Jev决策模型(System One)学习参考资料.md"
  - ".raw/AI相关学习资料/jev/Jev用于UI自动化测试可行性分析与AI测试工具横向对比.md"
  - ".raw/AI相关学习资料/jev/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性).md"
---

# Jev

**一句话结论：Jev 是 TypeSafe AI 的 System One 决策模型——输入结构化 state + 类型化问题，输出 Choice / Score / Noul 与校准概率、不生成任何文本，把「AI 的小判断」从生成式推理里剥出来，变成可阈值化、可测试的工程对象。**

## 是什么

Jev 是 TypeSafe AI 发布的一类 **System One Model（决策模型）**，把卡尼曼「系统 1 / 系统 2」的双系统认知模型工程化成一个 API：你给的不是提示词，而是**结构化程序状态（state）**；还回去的不是回复，而是**带校准概率的判断**。官方定位里它不做自回归生成，输出单位是「类型本身」而非「文本再解析成类型」。

它的世界观是：软件内部绝大多数决策本质是「系统 1 判断」（路由、分类、验证、护栏），产业界却一直在租用昂贵的「系统 2」模型来做。Jev 把这些小判断从生成式推理中剥离，让代码拥有控制流、模型只提供窄判断。

## 关键事实

| 项目 | 内容 |
|---|---|
| 发布方 | **TypeSafe AI**（美国旧金山，2024 年成立，创始人 Diogo Almeida，前 OpenAI 研究员） |
| 定位 | System One Model（决策模型），**不生成文本** |
| 三种原语 | **Choice**（≤255 选项）/ **Score**（2–10 有序档位）/ **Noul**（二值概率，无 confidence 字段） |
| 端点 | `POST https://api.typesafe.ai/v1/systemone` |
| 模型版本 | `jev-1.13.0`（2026-09-15 早期访问 → 2026-09-21 全面开放） |
| 定价 | **$0.042 / 百万输入 token，输出免费** |
| 硬约束 | **仅文本**（不支持图像/音频/视频）；仅托管、无自托管、不开放权重 |

## 在本库中的位置

Jev 是本库三篇长页的共同主题，分别对应「原理 / 应用 / 接入」：

- **[[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料|Jev 决策模型（System One）学习参考资料]]** — 原理底稿：双系统世界观、三原语、RLCD 校准、9 条 jaggedness 缺陷与第三方实测。
- **[[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev 用于 UI 自动化测试可行性分析与 AI 测试工具横向对比]]** — 应用篇：Jev 在 UI 自动化中的真实位置是「动作决策层」而非视觉大脑，并与 Midscene.js / Playwright MCP 横向对比。
- **[[wiki/AI相关学习资料/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)|TypeSafe Jev 国内使用指南]]** — 接入篇：官网导航、四条接入路径、实测连通性与自建兼容端点。

在范式坐标上，Jev 与 [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering]]、[[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering]] 不是替代关系：后两者解决「怎么组织推理」，Jev 解决「把哪一类判断从推理里剥出来」。

## 关联

- [[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料|Jev 决策模型（System One）学习参考资料]] — 原理、三原语与校准
- [[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev 用于 UI 自动化测试可行性分析与横向对比]] — 动作决策层定位与工具对比
- [[wiki/AI相关学习资料/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)|TypeSafe Jev 国内使用指南]] — 接入路径与实测连通性
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering 从概念到测试落地]] — 上位范式对照
- [[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering]] — Agent 决策循环范式对照

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料|Jev决策模型(System One)学习参考资料]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比|Jev用于UI自动化测试可行性分析与AI测试工具横向对比]] — 标签关联：AI测试
- [[wiki/实体/Playwright|Playwright]] — 标签关联：产品
- [[wiki/AI相关学习资料/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)|TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)]] — Claude Code主题关联
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/browser-use|browser-use]] — 标签关联：产品
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering从概念到测试落地]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Loop Engineering（循环工程）|Loop Engineering（循环工程）]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
