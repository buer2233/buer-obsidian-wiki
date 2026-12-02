# AI产品测试

来源：https://www.yuque.com/bbuer/ebdyfe/qhb87vmswfdn3bzg
抓取时间：2026-07-01

---

## 一、LLM产品测试经验

1. **权限测试：** 每个人的权限能看到的数据不同，AI不能越权检索当前人员无权限的数据。

2. **AI测试逻辑：** 也需要结合的业务逻辑进行测试。以购物场景为例，用户问AI"我这件商品是否可以退货"。AI需要查询用户的实际订单情况进行回答，比如客户未下单、下单未付款、下单未发货、下单已发货未收货、收货未超过7天且商品未打开保存完整等各种情况。查询不到的信息比如用户是否已经拆开商品等，还需要与用户确认状态。而不是用户问，AI没有依据的情况下就直接乱回答。

3. **AI 测试最有价值的地方：** 不是自动生成用例，而是帮你发现"没想到的场景"，让AI思考和扩充人容易忽略的测试场景。

---

## 二、了解幻觉检测

（待补充）

---

## 三、一致性评估

（待补充）

---

## 四、eval体系搭建

### 推荐工具

| 工具 | 定位 | GitHub地址 |
|------|------|-----------|
| **OpenAI Evals** | 行业标准 | https://github.com/openai/evals |
| **DeepEval** | 目前最火 | https://github.com/confident-ai/deepeval |
| **Promptfoo** | 企业落地最多 | https://github.com/promptfoo/promptfoo |
| **Ragas** | RAG领域事实标准 | https://github.com/explodinggradients/ragas |

### AI Eval最佳实践

**流程：** 建立评估体系 → 编写测试用例 → 自动化执行 → 分析改进 → 持续集成

**AI Eval的目标：** 确保AI应用的可靠性、稳定性、准确性与持续改进

**评估维度示例：** 准确性、相关性、完整性、幻觉、鲁棒性、安全性、延迟、成本等

### AI Eval工具全景对比

| 工具 | 核心定位 | 最像什么 | 适用场景 | 适合人群 | 主要特性 |
|------|---------|---------|---------|---------|---------|
| **OpenAI Evals** | 标准化工具集 | PYTEST | 模型基准评测 | 研究人员、平台开发者 | 覆盖多种主流基准、PYTHON原生易扩展 |
| **DeepEval** | 测试平台框架 | POSTMAN | Agent测试、复杂任务测试 | 开发者、测试工程师 | 强断言机制、最容易接入CI/CD |
| **Promptfoo** | 质量监控专家 | - | Prompt调优、模型对比 | DevOps工程师 | 可视化测试用例管理、支持大规模评测 |
| **Ragas** | RAG测试框架 | - | 企业RAG项目的效果评估 | AI解决方案团队 | 专注RAG评估维度、可复现可扩展 |
| **LM Harness** | 模型基准评测 | - | 模型研究、基准对比 | 模型开发团队 | 一键运行&结果报告 |

### 选择指南

- **快速选择：** 不同工具，各有所长，选择最适合你场景的那一个
- **好的AI应用，离不开可靠的评估体系**

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/语雀/learning/AI自动化开发计划|AI自动化开发计划]] — 同目录知识群
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — Claude Code主题关联
- [[wiki/个人信息/个人档案|个人档案]] — Claude Code主题关联
- [[wiki/个人信息/邓万鹏-AI自动化测试|邓万鹏-AI自动化测试]] — Claude Code主题关联
- [[wiki/实体/browser-use|browser-use]] — Claude Code主题关联
- [[wiki/语雀/claude-code/常用SKILL总结|常用SKILL总结]] — Claude Code主题关联
- [[wiki/软件测试学习资料/02_pytest必背学习资料|02_pytest必背学习资料]] — Claude Code主题关联
- [[wiki/软件测试学习资料/14_AI辅助测试工具必背学习资料|14_AI辅助测试工具必背学习资料]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
