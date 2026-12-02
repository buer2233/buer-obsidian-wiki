# Langfuse 学习资料：开源 LLM 可观测平台，以及它能给测试开发什么

> **适用人群**：8 年经验的测试开发工程师（SDET），主语言 Python + pytest，做过接口自动化与测试平台，正在补 AI 测试方向，需要判断「这个开源项目值不值得投入时间、能不能变成岗位工具」。
> **定制依据**：结合个人简历中的 AI 接口自动化 SKILL 项目（用例 438→674）、E9 接口自动化经验、browser-use + mitmproxy 技术栈，以及错题集里「AI 输出不可断言」「LLM 测试缺少量化指标」两类反复出现的薄弱点，本文把 Langfuse 拆成「可观测数据模型 / 架构范本 / 评测基础设施」三层来讲，而不是做一份功能罗列。
> **组织方式**：第 0 章给地图；第 1–5 章是「读得懂」——定位、概念模型、架构、部署、功能（每节含概念说明 / 核心要点 / 实用示例 / 测试视角）；第 6–8 章是「用得上」——横向对比、岗位价值、落地到你 SKILL 的四周方案；第 9 章是面试考点与自测。
> **建议节奏**：工作日每晚 40–60 分钟读一章（第 3、5 章各拆两晚），周末 2–3 小时做第 4 章的部署实验与第 8 章的代码骨架，全程约 8–10 小时。
> **更新日期**：2026-12-01（所有价格、版本、许可证均于当日核对官方页面）

---

## 目录

- 第 0 章 学习地图：为什么按这个顺序读
- 第 1 章 项目定位：它到底是什么、解决谁的什么问题
- 第 2 章 概念模型：七个对象把 LLM 应用拆开
- 第 3 章 架构解剖：七容器拓扑与「先落 S3 再入库」的写入路径
- 第 4 章 部署：三档方案与真实门槛
- 第 5 章 功能拆解：追踪、提示词、评测、实验、监控
- 第 6 章 横向对比：四条路线、十一个工具
- 第 7 章 对测试开发的三层价值
- 第 8 章 落地到你的 SKILL：四周路线与可运行骨架
- 第 9 章 面试考点速览与自测清单
- 附录 A 图表数据来源与口径说明
- 附录 B 参考资料

> 说明：本页右侧有标题导览（自动读取页面标题生成）。目录用纯文本列示，因为章节锚点由渲染器生成，手写链接会失效。

---

## 第 0 章 学习地图：为什么按这个顺序读

### 0-1 一句话先给结论

Langfuse 是**给「不确定输出」的软件做观测和评测的基础设施**。传统 APM 回答「服务活着吗、慢不慢、报不报错」；Langfuse 回答的是「模型这一步到底输出了什么、花了多少 token、质量够不够、改一版提示词之后有没有变差」。

它对你的价值不在「多一个工具」，而在于它把「AI 质量」变成了**可断言的数据**——这正是你做 AI 接口自动化时最缺的那一环。

### 0-2 三层地图

```text
┌──────────────────────────────────────────────────────────────┐
│ 第 4 层  应用层：它替你做什么                                  │
│   追踪(Tracing) │ 提示词管理 │ 评测(Evals) │ 数据集与实验       │
│   ← 第 5 章                                                   │
├──────────────────────────────────────────────────────────────┤
│ 第 3 层  架构层：它自己是怎么搭的（对你最可迁移）              │
│   Web/Worker 分离 → Redis/BullMQ 队列 → S3 缓冲 → ClickHouse   │
│   ← 第 3 章                                                   │
├──────────────────────────────────────────────────────────────┤
│ 第 2 层  模型层：它用什么概念描述一个 AI 应用                  │
│   Trace ⊃ Observation ⊃ Generation；Score 挂在任意层           │
│   ← 第 2 章                                                   │
├──────────────────────────────────────────────────────────────┤
│ 第 1 层  定位层：它是什么、不是什么、谁在维护                  │
│   ← 第 1 章                                                   │
└──────────────────────────────────────────────────────────────┘
```

**学习心法**：把它当成「你熟悉的 pytest + Allure + Jenkins 三件套，换成面向 LLM 的版本」。pytest 负责执行、Allure 负责看结果、Jenkins 负责门禁；Langfuse 里对应的就是 SDK 埋点、Trace 视图、Dataset + Experiment + Score 门禁。**你已有的测试工程直觉几乎全部可以平移，需要新学的只有「概率型输出怎么断言」这一件事。**

### 0-3 章节定位表

| 章节 | 讲什么 | 你的当前状态 | 本文定位 |
|---|---|---|---|
| 1 | 项目定位与归属 | 不熟悉 | 建立基本盘，避免把它当 APM |
| 2 | 概念模型 | 零基础 | 必须吃透，后面所有章节都建立在这七个对象上 |
| 3 | 架构解剖 | 做过测试平台，懂分层 | **重点章**，可直接迁移到测试平台设计 |
| 4 | 三档部署 | 本机 Windows + Docker 可用 | 动手章，先跑 lite 再决定要不要上 Compose |
| 5 | 功能拆解 | 会用 pytest 断言 | **重点章**，第 5.3 / 5.4 是你最缺的能力 |
| 6 | 横向对比 | 需要选型依据 | 决策章，含同量级成本换算 |
| 7 | 岗位价值 | 关心「能不能写进简历」 | 结论章 |
| 8 | 落地路线 | 有真实 SKILL 项目 | 行动章，含可运行代码骨架 |
| 9 | 面试考点 | 在准备跳槽 | 收口章 |

---

## 第 1 章 项目定位：它到底是什么、解决谁的什么问题

### 1-1 一句话定义与三层能力

#### 概念说明

Langfuse 官方自我描述是「开源 AI 工程平台（open source AI engineering platform）」，由四块拼成：**AI 网关（AI Gateway）+ 智能体可观测性（agent observability）+ 评测（evals）+ 提示词与技能管理（prompt / skill management）**，底座是 **OpenTelemetry（开放遥测标准，OTel）**。它可以自托管，也可以用官方云服务。

拆开看，它同时是三样东西：

| 身份 | 通俗解释 | 对应的传统测试工具 |
|---|---|---|
| **追踪后端** | 记录每一次模型调用、工具调用、检索步骤的输入输出、耗时、token、成本 | Allure / Jaeger，但记录的是「语义内容」而非仅 HTTP |
| **评测平台** | 用数据集跑批量实验，用规则或 LLM 当裁判打分，把分数存下来做趋势 | pytest + 参数化 + 报告，但断言对象是自然语言 |
| **提示词仓库** | 提示词版本化、贴标签、灰度发布、在线改不用发版 | 配置中心 + 灰度发布 |

#### 核心要点

- **核心卖点是「闭环」而不是单点强**：单看追踪，Jaeger/LangSmith 也能做；单看评测，Promptfoo/Braintrust 更强。Langfuse 的差异是「追踪到的坏样本 → 一键进数据集 → 跑实验 → 分数回写同一条 trace」，一个工具走完。
- **厂商中立**：不绑定 LangChain，不绑定某家模型。Python / JS 原生 SDK，Java / Go 及任意语言可通过 OTel 上报。
- **可自托管是它的护城河**：MIT 许可 + 全部件开源（Postgres / ClickHouse / Redis / MinIO），这是它在数据合规场景里打败 SaaS 对手的根本原因——对你在「代码与数据不出内网」的公司环境尤其关键。

#### 实用示例

最小可用链路只要三行环境变量 + 一个装饰器：

```bash
pip install langfuse
```

```bash
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_BASE_URL="http://localhost:3000"   # 自托管；云版用 https://cloud.langfuse.com
```

```python
from langfuse import observe

@observe()                      # 一个装饰器就是一个 span
def answer(question: str) -> str:
    return call_llm(question)
```

#### 测试视角

判断一个「可观测平台」是否合格，测试工程师应该先问四个问题：① 数据能不能自己查（有 API / SQL 出口吗）② 能不能在 CI 里做断言（分数可编程读取吗）③ 采样与保留策略是否可控 ④ 自托管时数据是否真的不出域。Langfuse 四项都是「是」，这也是它值得进入你工具链的前提。

### 1-2 基本盘：规模、许可证、归属变更

#### 概念说明

选开源项目先看三件事：**谁在用（规模）、什么许可（能不能商用）、谁在养（会不会烂尾）**。

#### 核心要点

| 项目 | 数据 | 说明 |
|---|---|---|
| 开源许可 | **MIT**（核心）；部分企业功能为 EE 许可 | MIT 允许商用、修改、私有部署，只需保留版权声明 |
| GitHub Star | **37,622** | 官方 press 页 2026-12-01 口径 |
| 使用规模 | **50,000+ 家公司**，21/50 家财富 50 强 | 官方口径 |
| SDK 安装量 | **6,500 万次/月** | 官方口径 |
| Docker 拉取 | **3,800 万次** | 官方口径 |
| 月处理量 | **1,100 亿+ 条 observation** | 官方自托管页口径，说明架构经过规模验证 |
| 成立 | 2023 年，YC W23 | 柏林 + 旧金山 |
| **归属变更** | **2026 年 1 月被 ClickHouse 收购** | 官方公告 + ClickHouse 官方博客 |

```metrics
{"title":"Langfuse 基本盘（官方口径，2026-12-01 核对）","items":[{"value":"37.6k","label":"GitHub Star","hint":"开源 LLM 工程平台第一梯队"},{"value":"50k+","label":"使用公司数","hint":"含 21 家财富 50 强"},{"value":"110B+","label":"月处理 observation","hint":"架构经规模验证"},{"value":"2026-01","label":"被 ClickHouse 收购","hint":"MIT 许可不变"}]}
```

**收购这件事要怎么看（重要）**：

- **利好**：数据库厂商需要 Langfuse 这类「AI 反馈回路」入口，会持续投入；官方明确承诺「继续作为开源项目支持，现有用户工作流不做突变」；Langfuse 本来就跑在 ClickHouse 上，整合是加深而非改造。
- **风险**：开源项目的商业化压力会上升，典型路径是「核心 MIT 不变 + 企业功能（SSO、RBAC、审计日志、实例管理 API）往 EE 收」。这已经体现在当前版本：**Organization Creators、Instance Management API、UI Customization 三项标注为 EE**。
- **对你的实际影响**：个人和小团队用 MIT 部分完全够；公司要 SSO/审计再谈企业版。**不要因为「被收购了」就排除它，也不要假设「永远全免费」。**

#### 实用示例

自托管时快速确认许可与版本：

```bash
curl -s https://api.github.com/repos/langfuse/langfuse | \
  python -c "import sys,json; d=json.load(sys.stdin); print(d['license']['spdx_id'], d['stargazers_count'], d['pushed_at'])"
```

#### 测试视角

许可证核对是测试工程师做技术选型时的「合规测试用例」：**MIT / Apache-2.0 可商用；ELv2（如 Arize Phoenix）是「源码可用」但有限制；BSL / SSPL 要谨慎**。第 6 章会逐个标注，这是很多团队踩过的坑。

### 1-3 它不是什么：三条边界

#### 概念说明

技术选型最常见的错误不是「选错工具」，而是「让工具干它不该干的活」。

#### 核心要点

| 常见误解 | 事实 | 后果 |
|---|---|---|
| 「它是 LLM 应用的 APM」 | 它记录语义内容（prompt/输出），但**不做主机、容器、网络层监控** | 别指望它替代 Prometheus / Datadog 基础设施监控 |
| 「它是测试管理平台」 | 它没有用例管理、缺陷流转、测试计划、需求追溯 | 不能替代 pytest / Allure / Jira / 测试平台 |
| 「它是评测框架」 | 它**承载**评测（存数据集、跑实验、存分数），但评测逻辑要你写或用它内置的 LLM-as-judge / code evaluator | 别指望开箱给出业务准确率 |
| 「它是模型网关」 | AI Gateway 是 beta 可选组件，主职是转发并记录，不做限流治理 | 需要多模型路由/降级要配 Portkey / LiteLLM |

**一句话边界**：**Langfuse 是「AI 应用的观测与评测底座」，不是「测试执行引擎」，也不是「运维监控」。**

#### 实用示例

判断某个需求该不该找 Langfuse：

```text
需求：想知道昨天哪类问题的回答质量下降了
  → Langfuse ✅（trace + score + dashboard 趋势）

需求：想给 300 条用例做回归，失败自动阻断发布
  → pytest 执行 + Langfuse 存分数与趋势，门禁逻辑在 CI 里写 ⚠️ 不是纯 Langfuse

需求：想看服务 CPU 和 GC
  → Langfuse ❌（Prometheus / Datadog）
```

#### 测试视角

把边界写进选型文档，比事后解释「为什么这个平台做不了需求追溯」便宜得多。**任何「可观测平台」的验收标准里都应该有一条：明确列出它不覆盖的能力。**

---

## 第 2 章 概念模型：七个对象把 LLM 应用拆开

### 2-1 七个对象与它们的从属关系

#### 概念说明

Langfuse 的世界观只有七个名词。理解它们的关系，比记 API 重要十倍。

```text
Session（会话，一次多轮对话）
 └── Trace（一次完整请求，一棵调用树）
      ├── Observation: span        业务步骤（"检索知识库"、"解析参数"）
      ├── Observation: generation  模型调用（含 model / token / cost）
      ├── Observation: event       瞬时事件（"触发兜底逻辑"）
      └── Score（评分，可挂 trace 或某条 observation）

Dataset（数据集）── DatasetItem（一条样本：input / expected_output / metadata）
      └── Dataset Run（一次实验）── 每条 item 产生 1 条 trace + N 个 score

Prompt（提示词）── 版本（version）+ 标签（label，如 production / staging）
```

| 对象 | 定义 | 关键属性 | 类比 |
|---|---|---|---|
| **Trace** | 一次端到端请求的完整调用树 | id、input、output、userId、sessionId、tags、version | 一个 pytest 用例的完整执行记录 |
| **Observation** | 树上的一个节点，三种类型 | name、startTime、endTime、level、input、output | 一条日志/一次函数调用 |
| **Generation** | Observation 的子类型，专指模型调用 | model、modelParameters、usage（token）、cost | 一次 HTTP 请求 + 计费 |
| **Session** | 多条 Trace 的归组（多轮对话） | sessionId | 一个用户旅程 |
| **Score** | 挂在 trace/observation/session 上的评分 | name、value、dataType、comment、configId | 断言结果 |
| **Dataset / Item** | 回归样本集 | input、expectedOutput、metadata | pytest 参数化数据 |
| **Prompt** | 版本化提示词 | version、label、config | 配置中心的配置项 |

#### 核心要点

1. **Trace 是「容器」，Observation 是「内容」**。SDK 里 `@observe` 默认创建 span；只有显式 `as_type="generation"` 或包住模型 SDK，才会带上 token 与成本。**这是新手最常犯的错：全部用默认 span，结果成本看板永远是 0。**
2. **Score 可以挂三层**：trace（整体质量）、observation（某一步）、session（整段对话）。选错层级会导致看板口径混乱。
3. **Dataset Run 会自动为每条样本生成 trace**，所以「实验」和「线上追踪」共用同一套数据结构——这是它比 Promptfoo 那类纯 CLI 评测更完整的地方。
4. **v4 起 trace 级 input/output 已弃用**，改为在**根 observation** 上用 `.update()` 写入。写代码时别再找 `trace.update()`。

#### 实用示例

一条完整的三层结构（根 span → 检索 → 生成），并显式区分 generation：

```python
from langfuse import get_client, observe

langfuse = get_client()

@observe(name="support-agent")                 # 根 span = trace 的根
def handle(question: str) -> str:
    docs = retrieve(question)                  # 内部再被 @observe 标记
    answer = generate(question, docs)

    # v4：trace 的 input/output 写在根 observation 上
    langfuse.update_current_span(
        input={"question": question},
        output={"answer": answer},
    )
    return answer

@observe(name="retrieve", as_type="span")
def retrieve(q: str):
    return ["doc-1", "doc-2"]

@observe(name="generate", as_type="generation")   # 关键：标成 generation 才有 token/成本
def generate(q: str, docs: list) -> str:
    return "answer"
```

#### 测试视角

**把这张从属图当断言设计的坐标系。** 一条用例失败时，你要能回答「是检索召回错了，还是生成歪了」。如果只打一个整体分，你永远只能得出「这条用例失败」；如果按 observation 分层打「召回命中率」「答案忠实度」两个分，才能定位到根因。**分层打点是 AI 测试与传统接口测试最大的方法论差异。**

### 2-2 三种 Observation 的选型

#### 概念说明

span / generation / event 不是风格选择，而是**数据能力的开关**。

#### 核心要点

| 类型 | 用途 | 自动能力 | 何时用 |
|---|---|---|---|
| `span` | 一个业务步骤（检索、校验、编排） | 计时、嵌套、输入输出 | 默认 |
| `generation` | 一次模型调用 | 计时 + **token 统计 + 成本换算 + 模型参数** | 任何调用 LLM 的地方 |
| `event` | 瞬时事件（无时长） | 记录某个时刻发生了什么 | 兜底触发、缓存命中、降级 |

⚠️ **面试陷阱**：被问到「怎么统计一次请求的成本」时，只答「记录 token 数」不够。正确答法是「把模型调用标记为 generation 类型，SDK 从响应里取 usage 字段，结合模型价格表换算成本，再按 trace / user / tag 维度聚合」——关键词是**类型标记 + 价格表 + 聚合维度**。

#### 实用示例

```python
from langfuse import get_client

langfuse = get_client()

with langfuse.start_as_current_observation(
    as_type="generation", name="llm-call", model="gpt-4.1"
) as gen:
    gen.update(input={"messages": [{"role": "user", "content": "为什么天是蓝的？"}]})
    text = "瑞利散射。"                       # 真实场景替换为模型返回
    gen.update(
        output=text,
        usage_details={"input_tokens": 12, "output_tokens": 8},
        metadata={"temperature": 0.2},
    )

# 瞬时事件：不走模型也要留痕
langfuse.create_event(name="cache-miss", input={"key": "faq-001"})
```

#### 测试视角

在测试报告里，「成本」应当是**一等指标**而不是附注。建议每个 SKILL 用例都断言「token 用量 ≤ 预算」，因为线上事故里「回答正确但成本翻十倍」比「答错」更常见，也更难在功能测试里发现。

### 2-3 与 pytest 概念的一一映射

#### 概念说明

你已经有一套成熟的测试心智模型，把 Langfuse 的概念贴上去，学习成本可以砍掉一半。

#### 核心要点

| pytest 世界 | Langfuse 世界 | 差异点 |
|---|---|---|
| 测试函数 | Trace | trace 由 SDK 运行时生成，不必显式创建 |
| fixture / 中间步骤 | Observation (span) | 自动嵌套，无需手动传上下文 |
| 被测请求 | Generation | 多了 token / cost 两个维度 |
| `assert` | **Score** | 断言结果**要落库**，否则无法做趋势 |
| `@pytest.mark.parametrize` | Dataset + DatasetItem | 数据集可在 UI 里改，不必改代码 |
| 一次完整跑批 | **Dataset Run（Experiment）** | 有 run 概念，可跨 run 逐条对比 |
| Allure 报告 | Trace 视图 + Dashboards | 可下钻到单条 observation |
| Jenkins 质量门禁 | Score 阈值 + Metrics API | 需要自己写门禁脚本 |

#### 实用示例

```python
# 传统写法：断言只存在于 CI 日志里，跑完就没了
def test_answer():
    out = agent("退货政策是什么")
    assert "7 天" in out

# Langfuse 写法：断言结果变成可查询的数据
from langfuse import get_client, observe

langfuse = get_client()

@observe(name="case-answer")
def run_case(question: str) -> str:
    return agent(question)

def test_answer():
    with langfuse.start_as_current_observation(as_type="span", name="pytest-case") as span:
        out = run_case("退货政策是什么")
        ok = "7 天" in out
        span.score_trace(                       # 断言 → score，落库可聚合
            name="contains_policy_days",
            value=1 if ok else 0,
            data_type="BOOLEAN",
            comment=out[:120],
        )
        assert ok
```

#### 测试视角

**这张映射表就是你和技术面试官聊「AI 测试怎么做」时的骨架。** 大部分候选人只会说「用 LLM 当裁判打分」，但说不出「分数存哪、怎么聚合、怎么和 CI 结合」。你能把 score 与 dataset run 讲清楚，就已经超过多数竞争者。

---

## 第 3 章 架构解剖：七容器拓扑与「先落 S3 再入库」的写入路径

> 这一章是本文对你**长期价值最高**的部分。Langfuse 的功能会变，但它解决「高吞吐写入 + 低延迟查询 + 不丢数据」的三元矛盾的手法，可以原样搬到你的测试平台。

### 3-1 七个容器各自负责什么

#### 概念说明

Docker Compose 部署会起 **7 个服务**：2 个应用容器 + 4 个存储组件 + 1 个可选网关。

```text
                    ┌──────────────┐
   你的应用 / SDK ──▶│  langfuse-web │  端口 3000：UI + 公开 API + 批量接收
                    └──────┬───────┘
                           │ 1) 原始事件直接写对象存储
                           ▼
                    ┌──────────────┐
                    │ MinIO / S3   │  端口 9090：原始事件 + 多模态大文件
                    └──────┬───────┘
                           │ 2) 只在 Redis 留一个引用
                           ▼
                    ┌──────────────┐
                    │ Redis/Valkey │  队列(BullMQ) + 缓存(API Key / Prompt)
                    └──────┬───────┘
                           │ 3) Worker 取活
                           ▼
                    ┌──────────────┐        ┌──────────────┐
                    │langfuse-worker│──4)──▶│  ClickHouse  │  traces/observations/scores
                    └──────┬───────┘        └──────────────┘
                           │
                    ┌──────────────┐
                    │  PostgreSQL  │  组织/项目/用户/API Key 等事务数据
                    └──────────────┘
```

| 组件 | 职责 | 为什么不能用别的东西替代 |
|---|---|---|
| **langfuse-web** | UI + API + 批量接收 | 无状态，可水平扩展 |
| **langfuse-worker** | 异步消费事件、写 ClickHouse | 与 web 分离，避免慢查询拖垮接收端 |
| **PostgreSQL** | 事务数据（组织、项目、用户、密钥、数据集元信息） | 强一致、事务 |
| **ClickHouse** | 追踪数据（trace、observation、score） | 列存 + 高压缩，百亿行仍可秒级聚合 |
| **Redis / Valkey** | 队列 + 缓存（API Key、Prompt 热数据） | 削峰 + 免数据库打穿 |
| **S3 / MinIO** | 原始事件落盘、多模态附件 | 廉价、可回放、解耦数据库可用性 |
| **AI Gateway**（beta，可选） | 转发模型请求并记录 | 让「不改代码」也能抓流量 |

#### 核心要点

- **Web 与 Worker 必须分离**：接收是「短平快」，入库是「重且慢」。合成一个进程的必然结果是「流量高峰时 API 超时」。
- **四种存储各有明确边界**：Postgres 管「是什么」，ClickHouse 管「发生了什么」，Redis 管「现在要做什么」，S3 管「原始长什么样」。**一个组件干两件事，就是架构债的起点。**
- **资源门槛来自这里**：官方给的 Compose 参考规格是 **4 核 / 16 GiB 内存 / 100 GiB 磁盘**，镜像合计约 **980 MB**。这不是虚标——ClickHouse 本身就吃内存。

#### 实用示例

只想起服务，不读源码：

```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up -d
# 约 2–3 分钟后
curl -s http://localhost:3000/api/public/health
# {"status":"OK","version":"..."}
```

浏览器打开 `http://localhost:3000` → 点 **Sign up** 创建第一个用户（**没有默认账号密码**）→ 建组织、建项目 → 拿 public / secret key。

#### 测试视角

部署验收至少五条：① 健康检查返回 OK ② 能创建项目与密钥 ③ SDK 上报后能在 UI 看到 trace ④ 停掉 ClickHouse 后上报不报错且重启能补数据（验证 S3 缓冲）⑤ 重启容器数据不丢（验证 volume）。第 ④ 条是这套架构的**核心卖点**，值得亲手做一次。

### 3-2 写入路径：为什么要先写 S3 再进 ClickHouse

#### 概念说明

这是 Langfuse 最值得学的一个设计。官方描述为「队列化追踪摄入（queued trace ingestion）」：所有 trace 先被 web 批量接收、**立刻写入 S3**，Redis 里只存一个引用；worker 再从 S3 取原始事件写进 ClickHouse。

#### 核心要点

| 朴素做法 | Langfuse 做法 | 差别 |
|---|---|---|
| API 收到请求 → 直接 INSERT 数据库 | API → S3（追加）→ Redis 引用 → Worker → ClickHouse | 写路径解耦 |
| 数据库抖动 = 上报失败 = SDK 丢数据 | 数据库抖动时事件已在 S3，可重放 | **不丢数据** |
| 突发流量直接打穿数据库 | 队列削峰，worker 按能力消费 | 抗尖峰 |
| 回放/重修需要另造日志 | 原始事件即日志，天然可回放 | 可追溯 |

配套的还有三个优化，都值得记：

1. **API Key 缓存在 Redis**：每次上报都校验密钥，若打数据库会瞬间成为瓶颈；缓存后未授权请求几乎零成本拒绝。
2. **Prompt 走读穿透缓存（read-through cache）**：SDK 首次拉取后本地缓存并在后台校验，热提示词不落库。
3. **多模态直传 S3**：视频/大图不经应用内存，SDK 直传对象存储，只在 trace 里留引用。

#### 实用示例

把同样的模式套到「测试结果上报」上（伪代码，语言无关）：

```python
# 传统测试平台：用例结束 → 同步写 MySQL → 高峰期必卡
def on_case_finish(result):
    db.insert("case_results", result)        # 慢查询直接拖垮执行机

# 缓冲模式：先落对象存储，再由消费者入库
def on_case_finish(result):
    key = f"raw/{result.run_id}/{result.case_id}.json"
    s3.put(key, json.dumps(result))          # 追加写，几乎不失败
    queue.push({"key": key})                 # 只传引用，消息体极小
```

#### 测试视角

**这就是你可以在面试里讲「我做过测试平台架构优化」的素材来源**：把「用例结果同步写库导致高峰期报表超时」改成「先落对象存储 + 队列异步入库」，并用「数据库停机 10 分钟期间上报零丢失」作为验收证据。一个有数字的架构故事，比十句「熟悉高并发」有用。

### 3-3 为什么是 ClickHouse 而不是 MySQL

#### 概念说明

追踪数据是典型的**写多读少、按时间范围聚合、字段极宽**的时序型数据。这类负载与 OLTP 数据库的设计目标相反。

#### 核心要点

| 维度 | MySQL（行存，OLTP） | ClickHouse（列存，OLAP） |
|---|---|---|
| 写入模式 | 单行事务、随机写 | 批量追加、顺序写 |
| 聚合查询 | 全表/索引扫描，行数上亿即慢 | 只读需要的列 + 向量化执行，百亿行可秒级 |
| 压缩率 | 一般 | 列内同质数据，压缩率极高（常 5–10 倍） |
| 更新/删除 | 强项 | 弱项（异步 mutation，代价高） |
| 适用 | 组织、用户、配置 | trace、observation、score |

Langfuse 的做法是**读写分离到极致**：需要更新的元数据放 Postgres；只追加的观测数据放 ClickHouse，并用「宽表 + 尽量不可变 + 避免读时 join」换取查询性能。

#### 实用示例

用一句话判断该放哪：

```text
会 UPDATE 的（项目配置、密钥、用户）        → Postgres
只 INSERT、按时间查、要聚合的（trace/分数） → ClickHouse
```

#### 测试视角

**不要为了「技术先进」在测试平台里上 ClickHouse。** 判定条件很硬：单表行数是否上千万、查询是否以时间范围聚合为主、是否几乎不更新。三条都满足才值得引入，否则运维成本远大于收益。**能说清「什么时候不该用」，是资深工程师的标志。**

### 3-4 五个可迁移的架构模式

#### 概念说明

把 Langfuse 的做法抽象成模式，就能脱离「Langfuse 专用」的语境复用。

#### 核心要点

| 模式 | 做法 | 迁移到测试平台 |
|---|---|---|
| **接收与处理分离** | Web 收、Worker 算 | 用例上报接口与报表计算分离 |
| **原始数据先落廉价存储** | 事件先写 S3，再入库 | 失败截图/日志先落对象存储，库里只存 URL |
| **引用代替载荷** | 队列消息只传 key | 消息体小，避免队列积压爆内存 |
| **热点读缓存** | 密钥、提示词缓存 | 用例元数据、环境配置缓存 |
| **宽表换查询** | 观测表去范式化 | 报表宽表预聚合，别在查询时 join 五张表 |

#### 实用示例

把「引用代替载荷」写成可检查的约定：

```python
# ❌ 队列里塞整个响应体，10MB 的截图会把队列打爆
queue.push({"case_id": cid, "screenshot": base64_png})

# ✅ 只传引用
queue.push({"case_id": cid, "screenshot_key": f"s3://bucket/{cid}.png"})
```

#### 测试视角

这五条可以变成你设计评审时的**检查清单**：任何「上报/采集/统计」类需求，逐条对照，命中三条以上就该重构。这比空谈「高可用」具体得多。

---

## 第 4 章 部署：三档方案与真实门槛

### 4-1 三档方案怎么选

#### 概念说明

Langfuse 提供三种落地形态，成本差两个数量级，**先选对档位比调优重要**。

| 档位 | 适用 | 依赖 | 首次可用时间 | 功能覆盖 |
|---|---|---|---|---|
| **A. langfuse-lite**（beta） | 本机开发、CI 沙箱、验证 SDK 用法 | 只需 Python 或 Node，**单进程 + 一个 SQLite 文件** | 约 30 秒 | 追踪 / 分数 / 数据集 / 实验；**无**提示词管理、看板、权限 |
| **B. Docker Compose** | 团队自建、内网合规、长期使用 | Docker + 7 个容器 | 约 5 分钟（首次拉镜像更久） | 全功能（除 EE） |
| **C. Langfuse Cloud** | 不想运维、要 SLA | 无 | 约 1 分钟 | 全功能 + 托管 |

#### 核心要点

- **lite 是「模拟器」不是「部署方案」**：官方明确说它无鉴权、单租户、只监听 127.0.0.1、不保证 API 兼容、不为负载设计。它的价值是「让 SDK 代码能跑起来并读回结果」，**不要拿它当团队服务**。
- **Compose 是「单机全栈」**：官方明确它没有高可用、没有扩缩容、没有备份。**生产要走 Kubernetes（Helm）或云厂商方案。**
- **Cloud 有数据驻留选项**：US / EU / JP / HIPAA 区域。对你所在的公司，「数据不出内网」通常直接排除 Cloud。

```chart
{"type":"donut","title":"Docker Compose 七容器镜像体积构成（约 980 MB 压缩）","center_label":"合计 MB","data":[{"label":"ClickHouse","value":267,"color":"#2563eb"},{"label":"Web","value":235,"color":"#0ea5e9"},{"label":"Worker","value":173,"color":"#38bdf8"},{"label":"Postgres","value":167,"color":"#64748b"},{"label":"MinIO","value":64,"color":"#f59e0b"},{"label":"Redis","value":44,"color":"#ef4444"},{"label":"AI Gateway","value":28,"color":"#94a3b8"}],"note":"数据来源：Langfuse 官方 Docker Compose 部署文档（2026-12-01）。注意这是镜像体积，不是运行时内存；ClickHouse 运行时内存占用会显著高于其镜像体积。"}
```

#### 实用示例

```bash
# 档位 A：零依赖，先验证「SDK 能通」
uvx langfuse-lite serve
export LANGFUSE_BASE_URL=http://localhost:3000
export LANGFUSE_PUBLIC_KEY=pk-lf-local      # 占位符，不校验
export LANGFUSE_SECRET_KEY=sk-lf-local
# 数据落在 ./.langfuse/lite.db，查看器在 http://localhost:3000

# 档位 B：团队自建
git clone https://github.com/langfuse/langfuse.git && cd langfuse
docker compose up -d
```

#### 测试视角

**验收要区分「能跑」和「能用」**：lite 能跑通说明你的埋点代码正确；Compose 能用说明链路完整。别用 lite 的体验去评价整套系统（它的看板、提示词管理都是 501），也别用 Compose 的资源开销吓退本地验证。

### 4-2 档位 A：langfuse-lite 与 pytest fixture（对你的独特价值）

#### 概念说明

`langfuse-lite` 是官方 2026 年推出的实验性组件：**一个进程 + 一个 SQLite 文件**，实现 Langfuse 公共 API 中「SDK 用于追踪与实验」的那一部分。Python 包还会**注册 pytest fixture**。

#### 核心要点

- **对测试开发是「零门槛入口」**：不用 Docker、不用账号、不用数据库，`pip install langfuse-lite` 就能在 pytest 里跑通「埋点 → 断言 → 读回」的闭环。
- **提供两个 fixture**：`langfuse_lite`（临时数据库的服务实例）与 `langfuse_lite_env`（自动设置 `LANGFUSE_*` 环境变量）。后者才是你在测试里该用的。
- **CLI 可以「机器读」结果**：`observations` / `tree` / `runs` / `compare` / `sql` / `export`，全部支持 `--json`，天然适合 CI 断言与 AI Agent 自检。
- **CI 里默认关闭遥测**：检测到 `CI` 环境变量即不发送；fixture 用的临时库也不发。

#### 实用示例

最小可运行的 pytest 用例（基于官方 README 示例）：

```python
# tests/test_agent_trace.py
def test_my_agent(langfuse_lite_env):        # LANGFUSE_* 已被自动设置
    run_my_agent()                            # 内部用 @observe 正常埋点
    out = langfuse_lite_env.cli("observations", "--json")
    assert "my-agent" in out                  # 读回证据，而不是只看日志
```

CI 里加一条「结构断言」——**检查 trace 里必须出现某个关键步骤**，这比断言自然语言输出稳定得多：

```bash
langfuse-lite tree "$TRACE_ID" --io --json | \
  python -c "import sys,json; t=json.load(sys.stdin); names=[o['name'] for o in t['observations']]; assert 'retrieve' in names, names"
```

#### 测试视角

**这是本文最实用的一条**：它把「AI 应用测试」从「断言字符串」升级为「断言调用结构」。结构断言（有没有调用检索、有没有重试、有没有走兜底）比内容断言（答案对不对）稳定一个数量级，而且**不带 LLM 裁判的主观性**。建议你的 SKILL 先用结构断言兜底，再叠语义断言。

### 4-3 档位 B：Docker Compose 的真实门槛

#### 概念说明

自托管的门槛不在「命令」，而在「资源 + 运维」。

#### 核心要点

| 项 | 官方口径 | 现实解读 |
|---|---|---|
| 服务数 | 7 | 一台机器跑全栈，任一容器挂都影响可用性 |
| 参考规格 | 4 核 / 16 GiB / 100 GiB | 8 GiB 机器大概率 OOM；笔记本建议只做验证 |
| 镜像体积 | 约 980 MB 压缩 | 首次拉取受网络影响，国内需配镜像源 |
| 启动时间 | 2–3 分钟（web 就绪） | 健康检查要轮询，别固定 sleep |
| 默认账号 | **无** | 必须 Sign up 自建，或走 headless initialization |
| 备份 | 未内置 | 要自己备 Postgres + ClickHouse + MinIO 三份 |
| 升级 | `docker compose up -d --pull always` | 注意背景迁移（background migrations）可能延后完成 |

**低成本起步建议**：先在本机用 Compose 跑通一次（验证 7 容器链路与 S3 缓冲容错），确认值得长期用之后，再决定「云主机自建（4C16G 起步）」还是「申请公司资源」。**不要在没跑通前就申请服务器。**

#### 实用示例

带健康检查的启动脚本（避免「起来了但没就绪」的假成功）：

```bash
docker compose up -d
ok=""
for i in $(seq 1 60); do
  if curl -sf http://localhost:3000/api/public/health > /dev/null; then ok=1; break; fi
  sleep 5
done
if [ -z "$ok" ]; then
  echo "5 分钟内未就绪，查看日志："
  docker compose logs --tail 80 langfuse-web
  exit 1
fi
echo "就绪"
```

#### 测试视角

把「部署」本身当被测系统写一份验收清单，比背命令有用：健康检查、首用户创建、密钥创建、上报可见、容器重启数据不丢、停 ClickHouse 期间上报不丢。**六条全过，才算「这套东西我能自己维护」。**

### 4-4 档位 C：Cloud 与价格结构

#### 概念说明

Cloud 按 **unit** 计费。unit 与实际写入的 observation 数量挂钩——**一个多步 Agent 的单次请求会拆成多个 unit**，所以「按 trace 数估成本」会系统性低估。

#### 核心要点

| 方案 | 月费 | 含用量 | 数据保留 | 用户数 | 关键门槛 |
|---|---|---|---|---|---|
| Hobby | $0 | 5 万 units | 30 天 | 2 | 仅社区支持 |
| Core | $29 | 10 万 units，超额 $8/10 万 | 90 天 | 不限 | — |
| Pro | $199 | 10 万 units，超额同上 | 3 年 | 不限 | SOC2 / ISO27001、HIPAA 区域 |
| Teams 附加 | +$300 | — | — | — | SSO、细粒度 RBAC |
| Enterprise | $2,499 起 | 10 万 units | 3 年 | 不限 | 审计日志、SCIM、SLA |

| 档位 | 摄取吞吐上限 | 一般 API 限流 |
|---|---|---|
| Hobby | 1,000 请求/分钟 | 30 请求/分钟 |
| Core | 4,000 请求/分钟 | 更高 |
| Pro | 20,000 请求/分钟 | 高 |

#### 实用示例

估算月费（Core 档）：

```text
月 observation 数 = 日请求数 × 平均每请求 observation 数 × 30
例：2,000 请求/天 × 6 个 observation × 30 = 36 万 units
费用 = 29 + ceil((360000 - 100000) / 100000) × 8 = 29 + 3 × 8 = 53 美元/月
```

#### 测试视角

做成本估算时**必须做实测采样**：拿一条真实用例跑一遍，从 UI 读数「这条 trace 产生了几个 observation」，再乘日请求量。凭「大概几条」估算，误差常在 3–5 倍。

---

## 第 5 章 功能拆解：追踪、提示词、评测、实验、监控

### 5-1 Tracing：三种埋点方式与选择标准

#### 概念说明

Langfuse 提供三种埋点粒度：**装饰器（最省事）、上下文管理器（最灵活）、手动 observation（最底层）**，另外支持 OTel 原生接入与「不改代码」的网关代理。

#### 核心要点

| 方式 | 写法 | 适用 | 代价 |
|---|---|---|---|
| 装饰器 | `@observe()` | 函数级、想快速覆盖 | 参数需可序列化；大对象要关 IO 捕获 |
| 上下文管理器 | `with langfuse.start_as_current_observation(...)` | 需要精确控制 name / type / model | 代码侵入稍多 |
| 手动 | `langfuse.create_score(...)` 等低层 API | 跨进程、异步、离线补数据 | 要自己管 id 与上下文 |
| OTel | OTLP 上报到 `/api/public/otel/v1/traces` | 已有 OTel 体系、Java/Go | 需理解 OTel 语义约定 |
| 网关代理 | AI Gateway / LiteLLM 代理 | 完全不想改业务代码 | 只拿到请求级信息，缺业务语义 |

#### 实用示例

跨服务/跨步骤传属性（用户、会话、版本、环境），这是做「按维度聚合」的前提：

```python
from langfuse import get_client, observe, propagate_attributes

langfuse = get_client()

@observe(name="pipeline")
def pipeline(user_id: str, session_id: str):
    with propagate_attributes(
        user_id=user_id,
        session_id=session_id,
        version="v1.2.0",              # 建议与代码版本/提示词版本对齐
        environment="staging",
        metadata={"skill": "ai-api-autotest"},
    ):
        return step_one()

@observe(name="step-one")
def step_one():
    return "ok"
```

短生命周期程序（脚本、CI 任务）**必须显式 flush**，否则进程退出时缓冲事件会丢：

```python
langfuse.flush()
```

#### 测试视角

**埋点的验收标准不是「有数据」，而是「维度齐全」**：每条 trace 至少带 `version + environment + user_id/session_id（如适用）+ 业务标签`。缺 version，你就无法回答「这次质量下降是哪个版本引入的」——这是线上 AI 事故复盘的第一个问题。

### 5-2 Prompt Management：提示词当代码管

#### 概念说明

把提示词从代码里抽出来，做成**带版本号、可贴标签、可灰度、可在 playground 里试跑**的资产。SDK 侧**客户端缓存 + 后台校验**，所以取提示词不会成为每次请求的延迟瓶颈。

#### 核心要点

| 能力 | 价值 | 对应你的经验 |
|---|---|---|
| 版本（version） | 每次改动留痕、可回滚 | 代码版本管理 |
| 标签（label） | `production` / `staging` / 自定义 | 环境隔离 + 灰度 |
| 客户端缓存 | 取 prompt 近乎零延迟 | 配置中心本地缓存 |
| Playground | 改完立刻试跑对比 | Postman / Swagger 试调 |
| 组合（composability） | 提示词片段复用 | 函数复用 |

#### 实用示例

```python
from langfuse import get_client

langfuse = get_client()

# 取 production 标签的版本；未发布则回落到代码里的兜底
prompt = langfuse.get_prompt("qa-system-prompt", label="production", fallback="你是测试助手…")

messages = prompt.compile(question="退货政策是什么")
print(prompt.version, prompt.config)     # 版本号与配置一并可读，便于写进 trace
```

#### 测试视角

**提示词版本必须进测试报告。** 否则「这次评测比上次差」到底是模型变了、代码变了还是提示词变了，无法归因。建议把 `prompt.version` 塞进 `propagate_attributes(version=...)`，让 trace 自带版本标签——**这是把「提示词治理」和「质量归因」打通的关键动作**。

### 5-3 Evaluation：三种评测手段与它们的适用边界

#### 概念说明

Langfuse 支持三类评分来源：**代码评估器（确定性规则）、LLM-as-a-Judge（模型当裁判）、人工标注（Human Annotation）**。三者不是替代关系，成本与可信度正好相反。

#### 核心要点

| 手段 | 成本 | 稳定性 | 适合判定 | 不适合判定 |
|---|---|---|---|---|
| 代码评估器 | 极低 | 100% 可复现 | 格式/JSON Schema/关键词/长度/正则/数值范围/工具是否被调用 | 语义正确性、语气 |
| LLM-as-a-Judge | 中（要调模型） | 有波动，需校准 | 忠实度、相关性、语气、是否符合评分细则 | 精确数值、必须 100% 确定的规则 |
| 人工标注 | 高 | 高但主观 | 黄金集标注、争议样本仲裁 | 全量回归 |

**四条实战纪律**：

1. **先用代码评估器把「能确定性判断的」全部拦掉**，只把真正需要语义判断的交给裁判模型。这能把测评成本降一个数量级。
2. **裁判模型必须校准**：拿 30–50 条人工标注样本，算裁判与人的一致率（Cohen's kappa 或简单一致率）。一致率低于 0.7 就不要用它做门禁。
3. **裁判提示词要固定版本**，并把它自己也当被测对象管理。
4. **分数必须可追溯到证据**：`comment` 里放判据摘要，否则三个月后没人知道这个 0.8 是怎么来的。

#### 实用示例

代码评估器（确定性断言，优先用）：

```python
import json

def json_schema_evaluator(*, input, output, expected_output, metadata, **kwargs):
    from langfuse import Evaluation
    try:
        data = json.loads(output)
        ok = isinstance(data.get("answer"), str) and "confidence" in data
        return Evaluation(name="valid_json_schema", value=1.0 if ok else 0.0,
                          comment="schema ok" if ok else output[:120])
    except Exception as e:
        return Evaluation(name="valid_json_schema", value=0.0, comment=f"parse error: {e}")
```

手工给当前 trace 打分类分（例如「是否走了兜底」）：

```python
from langfuse import get_client

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="check") as span:
    span.score_trace(
        name="routing",
        value="fallback",              # CATEGORICAL：值是字符串
        data_type="CATEGORICAL",
        comment="主模型超时后走兜底",
    )
```

#### 测试视角

**给一个可直接写进简历的方法论**：AI 质量门禁 = 代码评估器（必过，0 容忍）+ 结构断言（关键步骤必须出现）+ LLM 裁判（阈值，允许波动）+ 人工抽检（每周 20 条，校准裁判）。**四层里前三层能自动化，第四层保证自动化没跑偏。** 这套说法比「用 LLM 打分」专业得多。

### 5-4 Datasets & Experiments：把回归跑成可对比的实验

#### 概念说明

Dataset 是样本集，Experiment（Dataset Run）是「用某个 task 跑完整个样本集」的一次执行，每条样本产生一条 trace 与若干 score，run 之间可逐条对比。

#### 核心要点

- **样本三要素**：`input`、`expected_output`（可选）、`metadata`（放难度、来源、标签）。
- **task 函数签名固定**：`def task(*, item, **kwargs)`，从 `item.input` 取输入。
- **评估器分两级**：item 级（每条样本打分）与 run 级（聚合指标，如平均准确率）。
- **`max_concurrency` 控制并发**：跑大批量时必须设，否则打爆模型配额。
- **run 之间可对比**：换了模型或提示词，跑两次 run，逐条看「哪几条变好/变差」。

#### 实用示例

用本地数据跑一次实验（不依赖先在 UI 建数据集，最快验证）：

```python
from langfuse import get_client, Evaluation
from langfuse.openai import OpenAI

langfuse = get_client()

def task(*, item, **kwargs):
    resp = OpenAI().chat.completions.create(
        model="gpt-4.1",
        messages=[{"role": "user", "content": item["input"]}],
    )
    return resp.choices[0].message.content

def contains_expected(*, input, output, expected_output, **kwargs):
    ok = bool(expected_output) and expected_output.lower() in (output or "").lower()
    return Evaluation(name="contains_expected", value=1.0 if ok else 0.0)

def avg_contains(*, item_results, **kwargs):
    vals = [e.value for r in item_results for e in r.evaluations if e.name == "contains_expected"]
    return Evaluation(name="avg_contains", value=(sum(vals) / len(vals)) if vals else None)

result = langfuse.run_experiment(
    name="退货政策问答回归",
    description="提示词 v1.2.0 vs 数据集 baseline",
    data=[
        {"input": "退货政策是几天？", "expected_output": "7 天"},
        {"input": "能退运费吗？", "expected_output": "运费"},
    ],
    task=task,
    evaluators=[contains_expected],
    run_evaluators=[avg_contains],
    max_concurrency=3,
    metadata={"prompt_version": "v1.2.0", "model": "gpt-4.1"},
)
print(result.format())
```

用托管数据集跑（数据集在 UI 里维护，样本增删不用改代码）：

```python
dataset = langfuse.get_dataset("refund-faq")
result = dataset.run_experiment(
    name="prompt-v1.3.0 验证",
    task=task,
    evaluators=[contains_expected],
)
```

#### 测试视角

**这是「AI 回归测试」最接近传统自动化的地方**：数据集 = 参数化数据，run = 一次批量执行，score = 断言，run 对比 = 报告 diff。你要做的是把「每次发版跑一次 run，平均分不低于 baseline，且不允许出现某条样本从通过变失败」写成 CI 门禁——**回归防护的本质是「不允许劣化」，而不是「平均分够高」**。

### 5-5 Metrics、Dashboards、Alerts：从「能查」到「能预警」

#### 概念说明

Metrics API（v2）提供按维度聚合的数值；Dashboards 做可视化；Monitors 做阈值告警（支持 Slack、PagerDuty 等）。

#### 核心要点

| 能力 | 用途 | 注意 |
|---|---|---|
| Metrics API v2 | 拉聚合数据做自定义看板/门禁 | 有独立限流（Hobby 100 请求/天），别在循环里疯狂调用 |
| 自定义看板 | 按模型/版本/环境看成本、延迟、分数趋势 | 维度依赖埋点质量 |
| 告警 | 分数跌破阈值、成本突增、错误率升高 | 阈值要基于基线，不是拍脑袋 |

#### 实用示例

门禁脚本骨架（CI 里跑，拉取最近一次 run 的聚合分）：

```python
# 伪代码：具体指标名以 Metrics API 文档为准
import os, requests

resp = requests.get(
    f"{os.environ['LANGFUSE_BASE_URL']}/api/public/v2/metrics",
    params={"view": "observations", "fromTimestamp": "2026-11-01T00:00:00Z"},
    auth=(os.environ["LANGFUSE_PUBLIC_KEY"], os.environ["LANGFUSE_SECRET_KEY"]),
    timeout=30,
)
resp.raise_for_status()
# 断言逻辑：关键分数均值不低于基线、错误率不高于阈值
```

#### 测试视角

告警也要做「测试」：故意造一条低分 trace，确认告警能触发、能送达、能恢复。**没验证过触发的告警等于没有告警**，这条在 AI 质量告警上同样成立。

### 5-6 其他值得知道的能力

#### 概念说明

除了主线功能，几个「加分项」在面试里提到会显得你真用过。

#### 核心要点

| 能力 | 是什么 | 对测试的价值 |
|---|---|---|
| **AI Gateway**（beta） | 反向代理层：转发模型请求并自动记录 | 「不改代码先拿到全量流量」，适合接手遗留系统 |
| **Halo** | 平台内置助手，可跨大量 observation 检索 | 快速定位「哪类请求最贵/最差」 |
| **MCP 支持** | 通过 MCP 暴露指标查询能力 | 可让你的 AI Agent 自己查质量数据 |
| **Topics** | 用 HDBSCAN 对 trace 做主题聚类 | 从海量失败样本里自动归类问题，替代人工抽样 |
| **Code Evaluators** | 用 Python/Node 写确定性评估器，在平台侧运行 | 复杂规则不必塞进 CI 脚本 |
| **Human Annotation Queues** | 人工标注队列 | 建黄金集、校准裁判模型 |
| **数据脱敏** | 客户端/服务端掩码 | 合规场景必备（PII 不能进观测库） |

#### 实用示例

接手一个「没有任何埋点」的遗留 LLM 服务时，先用网关拿全量：

```text
应用 → Langfuse AI Gateway（改 base_url 即可） → 模型
                ↓
        自动生成 trace（请求/响应/token/延迟）
```

#### 测试视角

**Topics 聚类值得单独说**：AI 测试最痛的不是「跑用例」，而是「失败样本太多、人工看不完」。把线上失败 trace 聚类成 5–10 个主题，再按主题各挑 2 条做回归样本，就是一套**用数据驱动的测试集构建方法**——这个思路可以直接写进你的测试方案。

---

## 第 6 章 横向对比：四条路线、十一个工具

### 6-1 先分阵营，再比功能

#### 概念说明

这个赛道里的工具看起来都在「监控 LLM」，实际上解决的是四个不同环节的问题。**跨阵营比功能是无效对比**。

```text
① 追踪/评测平台（记录 + 评估 + 数据集）
   Langfuse · LangSmith · Braintrust · Arize Phoenix/AX · Opik · W&B Weave · MLflow

② 网关（Gateway：路由 + 限流 + 成本，顺带记录）
   Helicone · Portkey · LiteLLM · Langfuse AI Gateway(beta)

③ 评测 CLI / 框架（跑批打分，不做长期存储）
   Promptfoo · RAGAS · TruLens · DeepEval

④ APM 扩展（把 LLM 调用塞进既有运维体系）
   Datadog LLM Observability · New Relic AI Monitoring
```

#### 核心要点

| 你的问题 | 该看哪一类 |
|---|---|
| 「线上这条回答为什么变差」 | ① 追踪平台 |
| 「多模型怎么路由、怎么省钱、怎么限流」 | ② 网关 |
| 「发版前跑 300 条断言，不过就阻断」 | ③ 评测 CLI（或 ① 的实验能力） |
| 「AI 调用要和现有 APM、告警、值班打通」 | ④ APM 扩展 |

#### 实用示例

一个常见且合理的组合：

```text
Promptfoo（CI 里跑回归，快、免费、YAML 化）
   + Langfuse（线上追踪 + 数据集沉淀 + 分数趋势）
   + 现有 APM（基础设施指标）
```

#### 测试视角

**别追求「一个工具全包」**。真实团队里最常见的组合恰恰是「CLI 评测做门禁 + 平台做观测」。你在方案里写清「谁负责哪一段」，比堆一个万能平台更专业。

### 6-2 开源阵营对比

#### 概念说明

同为「开源」，许可证差别极大，直接决定能不能在公司内合法使用与二次开发。

#### 核心要点

| 工具 | 许可证 | 自托管 | 定位 | 强项 | 弱项 |
|---|---|---|---|---|---|
| **Langfuse** | **MIT**（核心），EE 功能另计 | ✅ 免费，Docker/K8s | 追踪+评测+提示词一体 | 闭环完整、OTel 原生、生态最大 | 资源开销大；自建要运维四件存储 |
| **Arize Phoenix** | **ELv2**（源码可用，非 OSI 开源） | ✅ 免费 | 本地优先的追踪与评测 | 评测原语最全，RAG/漂移分析强 | ELv2 有限制；生产要迁到 AX 商业版 |
| **Opik**（Comet） | **Apache-2.0** | ✅ | 评测优先的全栈平台 | 许可证最宽松、云档便宜（Pro $19） | 生态与集成数量少于 Langfuse |
| **Helicone** | 开源（网关型） | ✅ | 代理式可观测 | 改 base_url 即接入，成本/缓存/限流现成 | 语义深度浅；2026 年被 Mintlify 收购后进入维护模式 |
| **Promptfoo** | **MIT** | ✅（本地 CLI） | 评测 + 红队 CLI | CI 原生、YAML 即代码、红队能力独一档 | 不是追踪后端，无长期存储/看板 |
| **MLflow** | **Apache-2.0** | ✅ | ML 全生命周期 | 已有 ML 体系可直接复用；实验管理成熟 | LLM 可观测是后加能力，追踪体验偏弱 |
| **W&B Weave** | Apache-2.0（SDK） | 企业版 | ML 平台延伸 | 与 W&B 实验管理打通 | 自托管能力偏企业版 |
| **Laminar** | Apache-2.0 | ✅ | Agent 调试 | 可从缓存重放 trace 的调试器 | 生态新、集成少 |

⚠️ **许可证三个坑**：
1. **ELv2 ≠ 开源**：Arize Phoenix 属「源码可用」，可自用但限制「作为托管服务提供给第三方」。公司要拿它做对外 SaaS 就危险。
2. **「核心 MIT + EE 收费」是当前主流模式**，Langfuse 就是如此，选型时要确认「你要的功能是否落在 EE 区」（SSO、RBAC、审计、实例管理 API）。
3. **收购会改变治理**：Promptfoo 2026-03 被 OpenAI 收购（承诺保持 MIT）、Helicone 被 Mintlify 收购后转入维护模式。**开源承诺要看半年后的仓库活跃度，不看公告。**

#### 实用示例

一分钟核验许可证与活跃度（避免看二手文章）：

```bash
for repo in langfuse/langfuse Arize-ai/phoenix comet-ml/opik promptfoo/promptfoo; do
  curl -s "https://api.github.com/repos/$repo" | python -c "
import sys, json
d = json.load(sys.stdin)
print(f\"{d['full_name']:32s} {(d['license'] or {}).get('spdx_id','NOASSERTION'):12s} stars={d['stargazers_count']:>7} pushed={d['pushed_at'][:10]}\")
"
done
```

#### 测试视角

**把「许可证 + 最近一次提交时间 + 是否有企业版功能墙」作为开源选型的三条硬门禁。** 只写进选型文档不算数，要在 CI 或季度评审里定期复查——工具被收购、改协议、停维护，都是真实发生过的。

### 6-3 闭源收费阵营对比

#### 概念说明

闭源工具的卖点是「开箱即用 + 支持 SLA + 深度集成」，代价是价格、锁定与数据出域。

#### 核心要点

| 工具 | 免费档 | 付费档 | 自托管 | 强项 | 主要限制 |
|---|---|---|---|---|---|
| **LangSmith** | Developer：$0，1 席，5,000 trace/月，14 天 | Plus：**$39/席/月**，含 1 万 trace，超额约 $5/千 trace（按 0.005 LSU × $1） | **仅 Enterprise** | LangChain/LangGraph 最深集成、Studio、Agent Server | 按席位 + 按量双重计费；非 LangChain 项目优势减弱 |
| **Braintrust** | Starter：$0，1 GB / 1 万 score | Pro：**$249/月** | 企业混合 | 评测工作流最强：数据集、实验、评分门控 | 计量单位是 GB/score，成本难预估 |
| **Datadog LLM Obs.** | 试用 | **$160/月起**（首 10 万 LLM span） | ❌ | 与 APM/日志/基础设施联动 | 按 span 计费，量大后迅速昂贵 |
| **Portkey** | Developer 免费 | Production **$49/月** | 企业 | 网关能力强：路由、回退、护栏 | 观测深度浅，偏网关 |
| **Lunary** | 免费档 | Team **$20/席/月** | 部分 | 轻量、便宜 | 生态小 |
| **Arize AX** | — | Pro **$50/月起** | 企业 | 生产 AI 分析、漂移监控 | 与 Phoenix 双轨，功能边界需确认 |

#### 实用示例

LangSmith 的「席位 + 容量」双计费要这么算（5 人团队、100 万 trace/月、400 天保留）：

```text
席位：5 × $39 = $195
超额：(1,000,000 - 10,000) × $0.005 = $4,950
合计 ≈ $5,145/月
```

对比 Langfuse Cloud Core 同量级：`29 + 9 × 8 = $101/月`。**差距约 50 倍**——这不是说 LangSmith 不值，而是说「按 trace 计费的 SaaS 在规模化后成本会失控」，这正是自托管方案存在的经济理由。

```chart
{"type":"hbar","title":"同量级月费对比（100 万 units/trace 级 + 5 人团队，美元/月）","unit":"USD","note":"口径说明：Langfuse 按 unit（与 observation 数挂钩）计费，此处按 1 trace = 1 unit 的乐观口径估算，实际多步 Agent 会更贵；LangSmith 按 5 席 + 超额 0.005 LSU/trace 估算；Braintrust/Opik 的计量单位是 GB/score/span，无法与 trace 直接等价，标「起」仅表示入门价。数据核对日期 2026-12-01。","data":[{"label":"Langfuse 自托管（服务器估算）","value":100,"color":"#0f766e"},{"label":"Langfuse Cloud Core","value":101,"color":"#2563eb"},{"label":"Langfuse Cloud Pro","value":271,"color":"#3b82f6"},{"label":"Opik Pro（起）","value":19,"color":"#f59e0b"},{"label":"Braintrust Pro（起）","value":249,"color":"#a855f7"},{"label":"LangSmith Plus（5 席）","value":5145,"color":"#ef4444"}]}
```

```chart
{"type":"line","title":"月费随用量增长：Langfuse vs LangSmith（5 席，美元/月）","y_label":"美元/月","labels":["10 万","50 万","100 万","500 万"],"series":[{"name":"Langfuse 标准版","values":[29,61,101,421],"color":"#2563eb"},{"name":"Langfuse 专业版","values":[199,231,271,591],"color":"#0ea5e9"},{"name":"LangSmith","values":[645,2645,5145,25145],"color":"#ef4444"}],"note":"按官方公开价计算：Langfuse 标准版（Core）/ 专业版（Pro），超额 $8/10 万 units；LangSmith Plus $39/席 × 5 + 0.005 LSU/trace（$1/LSU）。未含折扣、税费与年付优惠。"}
```

#### 测试视角

**做选型对比时，统一计量单位是第一步**。厂商用 trace / unit / span / GB / score 五种口径，直接比「标价」会得出完全错误的结论。正确做法：拿你自己的真实流量画像（日请求数 × 每请求 observation 数）分别代入，再算三年总成本。**这张换算表本身就是面试里能讲 5 分钟的内容。**

### 6-4 选型决策树

#### 概念说明

把前面的信息压成可执行的判断路径。

```text
你的约束是什么？
├─ 数据不能出内网 / 有合规红线
│   ├─ 要一站式（追踪+评测+提示词） → Langfuse 自托管（4C16G 起）
│   └─ 只要 CI 评测门禁          → Promptfoo（本地 CLI，零基础设施）
├─ 已经深度使用 LangChain / LangGraph
│   └─ LangSmith（集成成本最低，但按席位+按量计费）
├─ 评测是核心诉求、要看实验对比做得细
│   ├─ 预算充足 → Braintrust
│   └─ 要开源 → Opik（Apache-2.0）或 Phoenix（注意 ELv2）
├─ 已有 Datadog 一套运维体系
│   └─ Datadog LLM Observability（联动价值 > 单点功能）
└─ 只想知道「哪个模型/功能在烧钱」
    └─ Helicone / Portkey（网关型，改 base_url 即可）
```

#### 核心要点

- **先排除，再选优**：合规先砍掉一批，生态再砍一批，剩下的比价格。
- **不要为了「未来可能用到」上重方案**：先用 Promptfoo 或 lite 验证「评测这套方法在我项目里跑不跑得通」，再决定是否上全栈。
- **混合是常态**：CLI 评测 + 平台观测 + APM 基础设施，三件套各司其职。

#### 实用示例

给自己写一张「决策记录」（ADR 风格），比记功能表有用：

```text
决策：AI 质量观测采用 Langfuse 自托管 + Promptfoo 门禁
约束：数据不出内网；团队 3 人；月 trace < 10 万
排除：LangSmith（仅企业版可自托管）、Datadog（数据出域、按 span 计费）
代价：需 4C16G 主机一台；需自行备份 Postgres/ClickHouse/MinIO
复核点：2027-Q1 复核许可证与 EE 功能墙变化
```

#### 测试视角

**选型的产出物应该是一份「决策记录 + 复核日期」**，而不是一张功能对比表。功能表半年就过期，决策记录能让你在一年后仍解释得清「为什么当初这么选」。

---

## 第 7 章 对测试开发的三层价值

### 7-1 第一层：直接当工具用

#### 概念说明

这是最短路径价值：**给你的 AI 接口自动化加一个「可回看的证据层」**。现在你的 SKILL 跑完一批用例，能留下的多半是日志和通过率；接上 Langfuse 后，每条用例都有一条可下钻的调用树。

#### 核心要点

| 你现在有什么 | 接上之后多什么 | 直接收益 |
|---|---|---|
| pytest 通过/失败 | 每次调用的 prompt、输出、token、耗时、成本 | 失败定位从「看日志猜」变成「点开看」 |
| 用例编号 | trace 上的 `version / environment / skill` 标签 | 能按版本、环境切片质量 |
| 报告截图 | 可检索的历史 trace | 三个月前的坏样本还能翻出来 |
| 人工挑失败样本 | Topics 聚类自动归类 | 样本挑选从人工变半自动 |

#### 实用示例

给一个已有用例加埋点，改动量不超过 5 行：

```python
from langfuse import observe, propagate_attributes

@observe(name="skill-generate-case")
def generate_case(api_spec: dict) -> dict:
    ...
    return case

# 调用侧：打上业务标签，方便后续切片
with propagate_attributes(
    version=SKILL_VERSION,
    environment=ENV,
    metadata={"case_type": "interface", "source": "mitmproxy"},
):
    generate_case(spec)
```

#### 测试视角

**验收标准**：任取一条历史失败用例，能在 30 秒内回答「它调了几次模型、每次输入输出是什么、花了多少 token、哪一步失败」。做不到，说明埋点维度不够。

### 7-2 第二层：当评测基础设施用

#### 概念说明

这是中期价值：**把「AI 输出质量」变成可门禁的数值**。你现在的 SKILL 大概率是「生成用例 → 人工看 → 觉得不错就用」，缺的是「一批样本跑下来，通过率多少、比上版好还是差」。

#### 核心要点

| 门禁层次 | 判据 | 稳定性 | 建议门槛 |
|---|---|---|---|
| L1 结构 | 关键步骤是否出现（检索/校验/重试） | 极高 | 必须 100% |
| L2 格式 | JSON Schema / 正则 / 长度 / 必需字段 | 极高 | 必须 100% |
| L3 规则 | 业务关键词、数值范围、引用来源可追溯 | 高 | ≥95% |
| L4 语义 | LLM 裁判分（忠实度、相关性） | 中 | ≥基线，且不许单条劣化 |
| L5 人工 | 每周抽检 20 条 | 高 | 校准用，不做门禁 |

#### 实用示例

把「不许劣化」写成 CI 逻辑（比只比平均值严格得多）：

```python
def assert_no_regression(new_scores: dict, baseline: dict, tol: float = 0.02):
    """new_scores / baseline: {item_id: score}"""
    regressions = [
        k for k, v in new_scores.items()
        if k in baseline and v < baseline[k] - tol
    ]
    assert not regressions, f"出现劣化样本：{regressions}"
    avg_new = sum(new_scores.values()) / len(new_scores)
    avg_base = sum(baseline.values()) / len(baseline)
    assert avg_new >= avg_base - tol, f"均值下降：{avg_base:.3f} → {avg_new:.3f}"
```

#### 测试视角

**「平均分没降」不等于「没劣化」。** 100 条样本里 3 条从 1.0 掉到 0.2、同时 3 条从 0.2 涨到 1.0，均值不变但产品明显变差。**单条劣化检测必须单独做一层**——这是 AI 回归与传统回归最大的指标设计差异，面试里讲出来很加分。

### 7-3 第三层：当架构范本学

#### 概念说明

这是长期价值：**它的架构决策可以变成你设计测试平台时的现成答案**。

#### 核心要点

| Langfuse 的做法 | 抽象成模式 | 你的测试平台可以用在哪 |
|---|---|---|
| Web 接收 / Worker 处理分离 | 读写分离 | 用例上报接口与报表计算解耦 |
| 事件先落 S3 再入库 | 缓冲写入 | 高峰期用例结果不丢 |
| 队列只传引用 | 消息瘦身 | 避免截图/日志撑爆队列 |
| 密钥与提示词缓存 | 热点缓存 | 用例元数据、环境配置 |
| ClickHouse 宽表 | 预聚合 | 报表不再 join 五张表 |
| OTel 作为中立协议 | 标准先行 | 埋点不绑定某家 APM |
| Dataset / Run / Score | 资产化 | 把「测试数据」变成可版本化资产 |

#### 实用示例

用一句话把架构映射说清楚（面试可直接用）：

```text
「我的测试平台借鉴了 Langfuse 的摄入模型：
 上报接口只做接收与落对象存储，入库由消费者异步完成，
 队列里只传存储 key。
 这样数据库抖动或高峰都不会导致用例结果丢失，
 代价是报表有秒级延迟——对我们可接受。」
```

#### 测试视角

**架构能力的证明方式，是「你说得出取舍」**。只说「我用了 ClickHouse」是堆技术；说「我用它是因为单表上亿行还要按时间聚合，代价是不能高频更新，所以元数据仍在 MySQL」才是设计。

### 7-4 边界与反模式

#### 概念说明

避免「学会了锤子，看什么都像钉子」。

#### 核心要点

| 反模式 | 为什么错 | 正确做法 |
|---|---|---|
| 用它替代测试管理平台 | 没有用例/缺陷/需求模型 | 测试管理归测试平台，质量数据归 Langfuse |
| 把 lite 当团队服务 | 无鉴权、单租户、单请求 | 只用于本地与 CI 沙箱 |
| 所有调用都标 generation | 成本统计被污染（非模型调用也计入） | 只有真实模型调用标 generation |
| 一上来就 K8s 高可用 | 团队 3 人维护不了 | 先 Compose 单机，有 SLA 需求再上 K8s |
| 只看平均分 | 掩盖单条劣化 | 均值 + 单条劣化双指标 |
| 全量数据进观测库 | 成本爆炸 + 合规风险 | 采样 + 脱敏 + 保留策略 |

#### 实用示例

采样与脱敏的保守配置思路：

```python
# 只对 10% 流量做完整 IO 捕获，其余只留元数据
import random

capture = random.random() < 0.1

@observe(capture_input=capture, capture_output=capture)
def call_model(prompt: str) -> str:
    ...
```

#### 测试视角

**做任何可观测性方案，先写「数据分级」**：哪些字段必须留原文（用于复现）、哪些必须脱敏（PII）、哪些只留摘要、保留多久。这份分级表是合规评审的入场券，也是你区别于「只会接 SDK」的证明。

---

## 第 8 章 落地到你的 SKILL：四周路线与可运行骨架

### 8-1 现状与缺口

#### 概念说明

结合你的实际情况（AI 接口自动化 SKILL，用例 438→674，pytest 体系，公司数据不出内网），先明确「接 Langfuse 到底补哪个洞」。

#### 核心要点

| 环节 | 现状（推断） | 缺口 | Langfuse 补什么 |
|---|---|---|---|
| 用例生成 | AI 生成 + 人工复核 | 生成质量无法量化 | 生成结果 → dataset + score，可对比版本 |
| 用例执行 | pytest + requests | 失败定位靠日志 | trace 树 + 每步 IO |
| 断言 | 状态码/字段/JSON Schema | 语义正确性无法断言 | LLM 裁判分 + 结构断言 |
| 回归 | 跑全量看通过率 | 无「劣化样本」检测 | run 对比 + 单条劣化门禁 |
| 成本 | 未统计 | 不知道哪类用例烧钱 | token/成本按标签聚合 |

#### 实用示例

先做一次「基线摸底」，不要一上来就全量接入：

```bash
# 1) 起 lite
uvx langfuse-lite serve

# 2) 挑 5 条代表性用例，加上 @observe，跑一遍
pytest tests/test_generate_case.py -k "smoke" -s

# 3) 读回，确认结构与成本可见
langfuse-lite observations --json | head -50
```

#### 测试视角

**接入的验收标准应当先定，再动手**：① 5 条用例能看到 trace ② 能读出每条 token 数 ③ 能按 `version` 切片 ④ 失败用例能定位到具体步骤。四条都过，再谈扩展。

### 8-2 目标架构：三层接入

#### 概念说明

把接入拆成三层，每层可独立上线、独立回滚，避免「一次大改」。

```text
第 3 层  回归与门禁（每周发版跑）
        Dataset + run_experiment + 「不许劣化」断言 + CI 阻断

第 2 层  断言层（每次执行都跑）
        结构断言（关键步骤出现）+ 格式断言（Schema）+ 分数写入

第 1 层  埋点层（最小改动，先上线）
        @observe 包住生成/执行函数 + propagate_attributes 打版本标签
```

#### 核心要点

- **第 1 层必须「零行为变更」**：只加装饰器，不改业务逻辑，可随时回滚。
- **第 2 层是收益最大的一层**：结构断言能拦住「模型没调工具就瞎编」这类最严重的故障。
- **第 3 层才需要数据集**：前期样本从失败 trace 里挑，不要凭空造。

#### 实用示例

三层对应的目录结构建议：

```text
tests/
├── conftest.py              # langfuse fixture / 环境变量 / 全局 tags
├── observability/
│   ├── trace_helpers.py     # 埋点封装（失败也要 flush）
│   └── evaluators.py        # 代码评估器集合
├── test_generate_case.py    # 用例生成（带 @observe）
└── regression/
    └── test_dataset_regression.py   # 数据集回归（第 3 层）
```

#### 测试视角

**分层上线的好处是「每层都能单独证明价值」**：第 1 层证明「可观测」，第 2 层证明「能拦住故障」，第 3 层证明「能防劣化」。分三次汇报，比一次性大改更容易获得认可。

### 8-3 可运行骨架：conftest + 断言 + CI

#### 概念说明

下面三段代码可以直接起手改，全部使用第 5 章已核实的 API。

#### 核心要点

- **conftest 负责「环境与会话」**：本地用 lite fixture，CI 用环境变量指向自托管/云。
- **断言 helper 负责「把断言变成分数」**：避免每个用例重复写 `score_trace`。
- **失败路径必须 flush**：否则最需要证据的失败用例恰好没有数据。

#### 实用示例

`tests/conftest.py`：

```python
import os
import pytest

# 本地开发：若装了 langfuse-lite，用它自动起服务并注入 LANGFUSE_*
# CI / 团队环境：直接用环境变量指向自托管实例
pytest_plugins = []

@pytest.fixture(scope="session", autouse=True)
def _langfuse_env():
    if os.getenv("LANGFUSE_BASE_URL"):
        yield
        return
    pytest.importorskip("langfuse_lite")
    from langfuse_lite import serve          # 提供 serve() 上下文管理器
    with serve() as env:                    # 自动分配端口 + 临时数据库
        os.environ.update(env)
        yield
```

`tests/observability/trace_helpers.py`：

```python
from langfuse import get_client

langfuse = get_client()

def score(trace_span, name: str, ok: bool, comment: str = ""):
    """把断言结果写成 BOOLEAN 分（0/1），落库后可聚合。"""
    trace_span.score_trace(
        name=name,
        value=1 if ok else 0,
        data_type="BOOLEAN",
        comment=comment[:200],
    )

def flush_safely():
    """pytest teardown / 失败分支都要调用，避免事件丢失。"""
    try:
        langfuse.flush()
    except Exception:
        pass
```

一个带结构断言的用例：

```python
from langfuse import get_client, observe
from tests.observability.trace_helpers import score, flush_safely

langfuse = get_client()

@observe(name="generate-case")
def generate_case(spec: dict) -> dict:
    return {"steps": ["retrieve", "generate"], "case": "..."}

def test_generate_case_has_retrieval():
    try:
        with langfuse.start_as_current_observation(
            as_type="span", name="pytest-case"
        ) as span:
            out = generate_case({"path": "/refund"})

            # L1 结构断言：关键步骤必须出现
            ok_struct = "retrieve" in out["steps"]
            score(span, "structure_has_retrieval", ok_struct, str(out["steps"]))

            # L2 格式断言：必需字段
            ok_schema = "case" in out
            score(span, "schema_has_case", ok_schema)

            assert ok_struct and ok_schema
    finally:
        flush_safely()
```

`.github/workflows/regression.yml`（核心片段）：

```yaml
- name: Run AI regression with Langfuse tracing
  env:
    LANGFUSE_BASE_URL: ${{ secrets.LANGFUSE_BASE_URL }}
    LANGFUSE_PUBLIC_KEY: ${{ secrets.LANGFUSE_PUBLIC_KEY }}
    LANGFUSE_SECRET_KEY: ${{ secrets.LANGFUSE_SECRET_KEY }}
  run: |
    pytest tests/ -q --junitxml=report.xml
```

#### 测试视角

**这段骨架的价值在「可回滚」**：把 `_langfuse_env` 的 fixture 去掉、把 `score()` 改成空实现，整套代码立刻退回纯 pytest。**接入可观测性时，必须保证「能不接」**——这是它敢上生产的前提。

### 8-4 四周排期

#### 概念说明

按「每周一个可交付结论」排，不按「学完再做」。

#### 核心要点

| 周 | 目标 | 交付物 | 验收 |
|---|---|---|---|
| 第 1 周 | 跑通链路 | lite 起服务 + 5 条用例带 trace | 能看到 trace 树与 token |
| 第 2 周 | 结构断言 | `trace_helpers.py` + 3 条结构断言用例 | 故意破坏一步，用例必须失败 |
| 第 3 周 | 数据集回归 | 20 条样本 + `run_experiment` + 劣化检测 | 两版提示词跑出可对比的 run |
| 第 4 周 | 自托管与门禁 | Compose 部署 + CI 接入 + 一份技术方案文档 | 六条部署验收全过 + CI 能阻断 |

#### 实用示例

第 2 周的「故意破坏」实验（证明断言真的有效）：

```python
# 临时把 retrieve 步骤去掉，跑 test_generate_case_has_retrieval
# 期望：用例 FAIL，且 trace 上 structure_has_retrieval = 0
```

#### 测试视角

**每周都要有「反向验证」**：断言加了不代表有效，必须构造一次失败，确认它能红。**没有反向验证的门禁，本质上只是装饰。**

---

## 第 9 章 面试考点速览与自测清单

### 9-1 高频考点速查表

| 考点 | 一句话答案 | 深挖点 |
|---|---|---|
| Langfuse 是什么 | 开源 LLM 工程平台：追踪 + 评测 + 提示词管理，OTel 底座，MIT | 与 APM、测试管理平台的边界 |
| Trace 与 Observation 关系 | Trace 是一次请求的调用树，Observation 是树上节点（span/generation/event） | generation 才带 token 与成本 |
| 为什么用 ClickHouse | 写多读少、按时间聚合、字段宽；列存 + 高压缩 + 向量化 | 代价：更新弱，所以元数据留 Postgres |
| 「先落 S3 再入库」解决什么 | 数据库抖动/高峰不丢数据，可重放 | 队列只传引用 |
| 怎么统计成本 | 标 generation + 取 usage + 价格表换算 + 按维度聚合 | 多步 Agent 会放大 unit 数 |
| 三种评测手段 | 代码评估器（确定）/ LLM 裁判（语义）/ 人工（校准） | 裁判一致率 <0.7 不能做门禁 |
| 怎么防 AI 回归劣化 | 数据集 + run + 单条劣化检测 + 均值双指标 | 「均值不降」会掩盖劣化 |
| 自托管门槛 | 7 容器、4C16G/100G、无默认账号、无内置备份 | 生产要 K8s 或云方案 |
| 许可证风险 | 核心 MIT + EE 功能墙；Phoenix 是 ELv2 | 收购后治理变化要看仓库活跃度 |
| 它不能做什么 | 不做基础设施监控、不做测试管理、不做模型路由治理 | 边界清晰才显得专业 |

### 9-2 自测清单

**基础层**

- [ ] 能用一句话说清 Langfuse 与 Datadog、pytest、Promptfoo 的分工（§1-3 / §6-1）
- [ ] 能画出 Trace / Observation / Session / Score / Dataset 的从属关系（§2-1）
- [ ] 能解释为什么「全部用默认 span」会导致成本看板失真（§2-2）
- [ ] 能说出 v4 里 trace 级 input/output 已弃用、要写在根 observation 上（§2-1）

**架构层**

- [ ] 能画出七容器拓扑并说清每个组件的唯一职责（§3-1）
- [ ] 能解释「先落 S3 再入库」解决了哪三个问题（§3-2）
- [ ] 能说出 ClickHouse 适合/不适合的负载特征（§3-3）
- [ ] 能把「接收/处理分离 + 引用代替载荷」迁移到自己的测试平台（§3-4）

**组件层**

- [ ] 能区分三种部署档位并说明 lite 为什么不能当团队服务（§4-1 / §4-2）
- [ ] 能写出 Compose 部署的健康检查脚本（§4-3）
- [ ] 能按 unit 口径估算 Cloud 月费（§4-4）
- [ ] 能写出 `@observe` 与 `start_as_current_observation` 两种埋点（§5-1）
- [ ] 能说出提示词版本必须进 trace 标签的理由（§5-2）
- [ ] 能设计「代码评估器优先、裁判兜底」的评测分层（§5-3）
- [ ] 能用 `run_experiment` 跑一次带 item/run 两级评估器的实验（§5-4）

**评测与选型层**

- [ ] 能解释「平均分不降 ≠ 没劣化」并举反例（§7-2）
- [ ] 能按统一计量单位换算 Langfuse 与 LangSmith 的同量级成本（§6-3）
- [ ] 能说出 ELv2 与 MIT 的差别及风险（§6-2）
- [ ] 能给出「数据不出内网」约束下的选型结论与代价（§6-4）

### 9-3 面试答题框架模板

被问到「你们怎么做 AI 应用的质量保障」时，用这个五段式：

```text
1. 观测（看得到）
   「每条请求都有 trace，按 observation 分层记录检索/生成/工具调用，
    带 version 与 environment 标签，能按版本切片。」

2. 断言（判得准）
   「先用代码评估器做确定性判断（Schema、必需步骤、关键词），
    只把语义判断交给 LLM 裁判，裁判用 50 条人工标注校准到一致率 0.8 以上。」

3. 回归（防劣化）
   「数据集 + experiment，每次发版跑一次 run。
    门禁是双指标：均值不低于基线，且不允许任何单条样本劣化超过阈值。」

4. 兜底（不失控）
   「线上采样 10% 做完整 IO 捕获并脱敏，异常样本进标注队列，
    聚类后按主题补进数据集，形成闭环。」

5. 取舍（有边界）
   「观测平台不承担测试管理；自托管换来数据不出域，
    代价是要自己维护四件存储，所以先单机再谈高可用。」
```

**为什么这个框架好用**：它把「工具名」换成了「能力名」。面试官在意的是你能否设计一套体系，而不是你背过几个产品名。

---

## 附录 A 图表数据来源与口径说明

本文未使用第三方截图，所有图表均为矢量重绘，数据取自官方页面（检索日期 2026-12-01）。

| 图号 | 位置 | 内容 | 数据来源 | 口径说明 |
|---|---|---|---|---|
| 图 1 | §0-2 | 四层学习地图 | 本文自绘 | 结构示意，无外部数据 |
| 图 2 | §1-2 | 关键指标 KPI 卡 | Langfuse 官方 Press 页 | stars / 公司数 / 月处理量均为官方口径 |
| 图 3 | §3-1 | 七容器拓扑 | Langfuse 自托管文档 Architecture | 结构示意；端口 3000/9090/3031 |
| 图 4 | §4-1 | 镜像体积 donut | Langfuse Docker Compose 文档「Sizes」 | 压缩后镜像体积（MB），合计约 980 |
| 图 5 | §6-3 | 同量级月费 hbar | Langfuse / LangSmith 官方定价页 | 100 万 unit/trace + 5 人；Langfuse 按 1 trace = 1 unit 乐观估算 |
| 图 6 | §6-3 | 成本随量增长 line | 同上，按公开价计算 | 未含折扣、税费、年付优惠 |
| 图 7 | §8-2 | 三层接入架构 | 本文自绘 | 落地建议，非官方架构 |

**口径风险提示**：
1. 厂商计量单位不同（unit / trace / span / GB / score），任何「跨厂商单价对比」都只能作为**量级参考**，不能作为采购依据。
2. Star 数、定价、许可证会变。本文所有数字都标注了检索日期，**引用前请复核当日官方页面**。
3. 镜像体积 ≠ 运行时内存。ClickHouse 运行时内存占用显著高于镜像体积，4C16G 是官方给的整机参考值。

---

## 附录 B 参考资料

### B.1 官方文档与规范（检索日期：2026-12-01）

| 来源 | 标题 | 链接 |
|---|---|---|
| Langfuse Docs | Self-host Langfuse（架构与组件） | https://langfuse.com/self-hosting |
| Langfuse Docs | Docker Compose Deployment（规格/端口/无默认账号） | https://langfuse.com/self-hosting/deployment/docker-compose |
| Langfuse Docs | Pricing（Hobby/Core/Pro/Enterprise 与限流） | https://langfuse.com/pricing |
| Langfuse Docs | Python SDK Overview（v5，需服务端 ≥ v4.59.0） | https://langfuse.com/docs/sdk/python/sdk-v3 |
| Langfuse Docs | Instrumentation（@observe / propagate_attributes） | https://langfuse.com/docs/observability/sdk/instrumentation |
| Langfuse Docs | Experiments via SDK（run_experiment / Evaluation） | https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk |
| Langfuse Docs | Custom Scores（create_score / score_trace / data_type） | https://langfuse.com/docs/evaluation/evaluation-methods/custom-scores |
| Langfuse Docs | langfuse-lite（单进程 SQLite + pytest fixture） | https://langfuse.com/docs/langfuse-lite |
| Langfuse | Press & Media（公司事实、MIT、收购、指标） | https://langfuse.com/press |
| ClickHouse Blog | ClickHouse acquires Langfuse | https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability |
| GitHub | langfuse/langfuse（仓库、License、Releases） | https://github.com/langfuse/langfuse |
| PyPI | langfuse-lite（0.1.1，MIT，CLI 与 fixture） | https://pypi.org/project/langfuse-lite/ |
| LangChain | LangSmith Plans and Pricing | https://www.langchain.com/pricing-langsmith |
| Promptfoo | 仓库与文档（MIT，2026-03 归 OpenAI） | https://github.com/promptfoo/promptfoo |

### B.2 本地知识库与已有资料

| 文件 | 用途 |
|---|---|
| `学习资料/AI相关学习资料/大模型必学基础知识.md` | 本文的 LLM 基础概念（token、采样、上下文）不再重复，需前置阅读 |
| `学习资料/AI相关学习资料/OWASP-LLM-Top10-2025与大模型安全测试.html` | 安全评测维度，与本文 §5-3 的评测分层互补 |
| `学习资料/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版.md` | AI 产品测试的方法论框架，本文为其提供「工具实现」 |
| `个人能力评估总结.md` | 能力项编号与掌握度，用于判断本文应重点补哪一节 |
| `错题集/错题集索引.md` | 「AI 输出不可断言」类错题的对应补强材料 |

### B.3 本文与已有资料的边界

| 主题 | 已有资料覆盖 | 本文补充 |
|---|---|---|
| LLM 原理 | 大模型必学基础知识：token、Transformer、采样、幻觉 | 不重复；仅在需要时引用概念 |
| AI 产品测试方法论 | AI产品测试进阶路线：评测维度、badcase 分类 | 本文补「用什么工具把方法论落成流水线」 |
| 大模型安全 | OWASP-LLM Top10：攻击面与防护 | 本文补「质量侧」的观测与评测（非安全侧） |
| 可观测平台选型 | **空白** | 本文核心：Langfuse 深度拆解 + 11 工具横向对比 + 成本换算 |
| 测试平台架构 | 零散经验（E9 接口自动化） | 本文补「高吞吐写入 + 低延迟查询」的架构模式 |

---

*本文件由 WorkBuddy 基于个人档案、能力评估矩阵与官方文档检索结果生成，日期 2026-12-01。*
*建议配合 `每日学习/` 的每日内容一起使用；学完第 9 章自测清单后，可请 AI 出题验收。*
