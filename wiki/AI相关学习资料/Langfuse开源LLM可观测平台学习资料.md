---
type: note
title: "Langfuse 学习资料：开源 LLM 可观测平台"
source: ".raw/AI相关学习资料/Langfuse开源LLM可观测平台学习资料.md"
created: 2026-12-02
updated: 2026-12-02
tags:
  - LLM可观测
  - Langfuse
  - AI测试
status: live
related:
  - "[[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI 产品测试进阶路线（进阶版）]]"
  - "[[wiki/软件测试学习资料/13_AI产品测试方法论学习资料|AI 产品测试方法论]]"
  - "[[wiki/软件测试学习资料/AI Agent与Skill测评方案及落地实践|AI Agent 与 Skill 测评方案]]"
  - "[[wiki/软件测试学习资料/10_RAG测试必背学习资料|RAG 测试必背]]"
  - "[[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]]"
  - "[[wiki/AI相关学习资料/index|AI 相关学习资料索引]]"
---

# Langfuse 学习资料：开源 LLM 可观测平台

> **一句话定义**：Langfuse 是**给「不确定输出」的软件做观测与评测的基础设施**——传统 APM 回答「服务活着吗、慢不慢、报不报错」，它回答「模型这一步输出了什么、花了多少 token、质量够不够、改一版提示词之后有没有变差」。

**核心命题**：它的价值不在「多一个工具」，而在于把「AI 质量」变成**可断言的数据**。四块能力拼成——AI 网关 + 智能体可观测性 + 评测（evals）+ 提示词/技能管理，底座是 OpenTelemetry（OTel），核心 MIT 许可，可自托管。学习心法：把它当「pytest + Allure + Jenkins 换成 LLM 版」——SDK 埋点对应 pytest、Trace 视图对应 Allure、Dataset + Experiment + Score 对应质量门禁。**已有的测试工程直觉几乎全能平移，要新学的只有「概率型输出怎么断言」。**

> [!warning] 时效声明
> 源文写作时间 **2026-12-01**，Star 数、定价、许可证、镜像体积、版本号均为当日官方口径，**数据可能已过期**，引用前须复核官方页面。

## 一、定位与基本盘

| 身份 | 通俗解释 | 对应传统测试工具 |
|---|---|---|
| **追踪后端** | 记录每次模型/工具调用、检索步骤的 IO、耗时、token、成本 | Allure / Jaeger，但记的是「语义内容」而非仅 HTTP |
| **评测平台** | 数据集跑批量实验，规则或 LLM 当裁判打分，分数存下做趋势 | pytest + 参数化 + 报告，断言对象是自然语言 |
| **提示词仓库** | 提示词版本化、贴标签、灰度、在线改不用发版 | 配置中心 + 灰度发布 |

**基本盘（官方口径，2026-12-01）**：MIT 核心许可（部分企业功能为 EE）；GitHub Star **37,622**；**50,000+ 家公司**在用，含 21/50 家财富 50 强；SDK 安装 **6,500 万次/月**；Docker 拉取 3,800 万次；月处理 **1,100 亿+ 条 observation**；2023 年成立（YC W23，柏林 + 旧金山）；**2026 年 1 月被 ClickHouse 收购**。

**收购的双面解读**：利好是数据库厂商需要「AI 反馈回路」入口必持续投入，且 Langfuse 本就跑在 ClickHouse 上，整合是加深而非改造；风险是商业化压力上升，典型路径为「核心 MIT 不变 + 企业功能往 EE 收」——当前 EE 项为 **Organization Creators、Instance Management API、UI Customization**。个人/小团队用 MIT 够用，公司要 SSO/审计再谈企业版。

**三条边界**：① 不是 APM——不做主机/容器/网络监控，替代不了 Prometheus/Datadog；② 不是测试管理平台——没有用例管理、缺陷流转、需求追溯；③ 不是评测框架——它**承载**评测（存数据集、跑实验、存分数），评测逻辑要你写；AI Gateway 只是 beta 可选组件，不做限流治理（多模型路由/降级要配 Portkey / LiteLLM）。

## 二、概念模型：七个对象

```text
Session ── Trace（一次请求，一棵调用树）
             ├── Observation: span / generation / event
             └── Score（可挂 trace / observation / session）
Dataset ── DatasetItem（input / expected_output / metadata）
        └── Dataset Run ── 每条 item 产生 1 条 trace + N 个 score
Prompt ── 版本（version）+ 标签（label：production / staging）
```

| 对象 | 定义 | 关键属性 | 类比 |
|---|---|---|---|
| **Trace** | 一次端到端请求的完整调用树 | id、input、output、userId、sessionId、tags、version | 一条 pytest 用例执行记录 |
| **Observation** | 树上的节点，三种类型 | name、start/endTime、level、input、output | 一条日志 / 一次函数调用 |
| **Generation** | Observation 子类型，专指模型调用 | model、modelParameters、usage、cost | 一次 HTTP 请求 + 计费 |
| **Session** | 多条 Trace 的归组（多轮对话） | sessionId | 一个用户旅程 |
| **Score** | 挂在 trace/observation/session 上的评分 | name、value、dataType、comment | 断言结果 |
| **Dataset / Item** | 回归样本集 | input、expectedOutput、metadata | pytest 参数化数据 |
| **Prompt** | 版本化提示词 | version、label、config | 配置中心配置项 |

**四个易错点**：① Trace 是容器、Observation 是内容——`@observe` 默认建 span，只有显式 `as_type="generation"` 或包住模型 SDK 才带 token 与成本，**全用默认 span 会让成本看板永远是 0**；② Score 可挂三层（trace/observation/session），选错层级导致看板口径混乱；③ Dataset Run 自动为每条样本生成 trace，实验与线上追踪共用同一套数据结构；④ **v4 起 trace 级 input/output 已弃用**，改为在**根 observation** 上 `.update()` 写入。

| 类型 | 用途 | 自动能力 | 何时用 |
|---|---|---|---|
| `span` | 业务步骤（检索、校验、编排） | 计时、嵌套、输入输出 | 默认 |
| `generation` | 一次模型调用 | 计时 + **token 统计 + 成本换算 + 模型参数** | 任何调 LLM 的地方 |
| `event` | 瞬时事件（无时长） | 记录某时刻发生了什么 | 兜底触发、缓存命中、降级 |

> [!tip] 面试陷阱
> 「怎么统计一次请求的成本？」只答「记录 token 数」不够。正确答法：**把模型调用标为 generation → SDK 从响应取 usage → 结合价格表换算 → 按 trace / user / tag 维度聚合**。关键词是类型标记 + 价格表 + 聚合维度。

**与 pytest 的一一映射**：测试函数→Trace（SDK 运行时生成）；fixture/中间步骤→Observation(span)（自动嵌套）；被测请求→Generation（多 token/cost 两维）；`assert`→**Score**（结果要落库才可做趋势）；`parametrize`→Dataset + Item（可在 UI 改，不必改代码）；一次跑批→**Dataset Run**；Allure 报告→Trace 视图 + Dashboards（可下钻到单条 observation）；Jenkins 门禁→Score 阈值 + Metrics API（门禁脚本自己写）。

## 三、架构：七容器与「先落 S3 再入库」

Docker Compose 起 **7 个服务**：2 个应用容器 + 4 个存储组件 + 1 个可选网关。

```text
SDK ──▶ langfuse-web（3000：UI + 公开 API + 批量接收）
           │ 1) 原始事件直接写对象存储
           ▼
        MinIO / S3（9090：原始事件 + 多模态大文件）
           │ 2) 只在 Redis 留一个引用
           ▼
        Redis / Valkey（BullMQ 队列 + API Key / Prompt 缓存）
           │ 3) Worker 取活
           ▼
        langfuse-worker ──4)──▶ ClickHouse（traces / observations / scores）
           │
        PostgreSQL（组织 / 项目 / 用户 / API Key 等事务数据）
```

| 组件 | 唯一职责 | 为什么不能替代 |
|---|---|---|
| **langfuse-web** | UI + API + 批量接收 | 无状态，可水平扩展 |
| **langfuse-worker** | 异步消费事件、写 ClickHouse | 与 web 分离，避免慢查询拖垮接收端 |
| **PostgreSQL** | 事务数据（组织、项目、用户、密钥、数据集元信息） | 强一致、事务 |
| **ClickHouse** | 追踪数据（trace、observation、score） | 列存 + 高压缩，百亿行秒级聚合 |
| **Redis / Valkey** | 队列 + 缓存（API Key、Prompt 热数据） | 削峰 + 免数据库打穿 |
| **S3 / MinIO** | 原始事件落盘、多模态附件 | 廉价、可回放、解耦数据库可用性 |

**写入路径（queued trace ingestion）——最值得学的设计**：trace 先被 web 批量接收、**立刻写 S3**，Redis 只存引用，worker 再从 S3 取原始事件写进 ClickHouse。对比朴素做法「API 收到 → 直接 INSERT」：数据库抖动时事件已在 S3 可重放（**不丢数据**）；突发流量由队列削峰（**抗尖峰**）；原始事件即日志（**可回放重修**）。配套三优化：API Key 缓存 Redis（否则每次上报都校验、打库即瓶颈）、Prompt 走读穿透缓存（SDK 本地缓存 + 后台校验）、多模态直传 S3（大文件不经应用内存，只留引用）。

**为什么是 ClickHouse 而不是 MySQL**：追踪数据是「写多读少、按时间范围聚合、字段极宽」的时序型负载，与 OLTP 目标相反。行存随机写/事务强，但上亿行聚合慢；列存批量顺序写 + 向量化 + 5–10 倍压缩，代价是更新删除弱（异步 mutation）。Langfuse 的做法是读写分离到极致：**会 UPDATE 的（项目配置、密钥、用户）放 Postgres，只 INSERT、按时间查、要聚合的（trace/分数）放 ClickHouse**。引入 ClickHouse 的三条硬条件：单表上千万行、查询以时间范围聚合为主、几乎不更新——三条都满足才值得，否则运维成本大于收益。

**五个可迁移模式**：接收与处理分离（Web 收/Worker 算 → 上报接口与报表计算解耦）；原始数据先落廉价存储（失败截图/日志落对象存储，库里只存 URL）；引用代替载荷（队列只传 key——`{"screenshot_key": "s3://bucket/x.png"}`，而非塞 base64 原文，避免 10MB 截图打爆队列）；热点读缓存（用例元数据、环境配置）；宽表换查询（报表宽表预聚合，别查询时 join 五张表）。

## 四、部署：三档方案与真实门槛

| 档位 | 适用 | 依赖 | 首次可用 | 功能覆盖 |
|---|---|---|---|---|
| **A. langfuse-lite**（beta） | 本机开发、CI 沙箱、验证 SDK | 只需 Python/Node，**单进程 + 一个 SQLite** | 约 30 秒 | 追踪/分数/数据集/实验；**无**提示词管理、看板、权限 |
| **B. Docker Compose** | 团队自建、内网合规、长期用 | Docker + 7 容器 | 约 5 分钟（首次拉镜像更久） | 全功能（除 EE） |
| **C. Langfuse Cloud** | 不想运维、要 SLA | 无 | 约 1 分钟 | 全功能 + 托管 |

**lite 是「模拟器」不是部署方案**：无鉴权、单租户、只监听 127.0.0.1、不保证 API 兼容、不为负载设计，只用于「让 SDK 跑起来并读回结果」。**Compose 是「单机全栈」**：官方明确无高可用、无扩缩容、无内置备份，生产要走 Kubernetes（Helm）或云方案。**Cloud 有数据驻留选项**（US/EU/JP/HIPAA），「数据不出内网」通常直接排除。

```bash
uvx langfuse-lite serve                     # 档位 A：数据落 ./.langfuse/lite.db
export LANGFUSE_BASE_URL=http://localhost:3000
export LANGFUSE_PUBLIC_KEY=pk-lf-local      # 占位符，不校验
export LANGFUSE_SECRET_KEY=sk-lf-local

git clone https://github.com/langfuse/langfuse.git && cd langfuse   # 档位 B
docker compose up -d
curl -s http://localhost:3000/api/public/health                     # {"status":"OK",...}
# 浏览器打开 3000 → Sign up（无默认账号密码）→ 建组织/项目 → 取 key
```

**Compose 真实门槛**：服务数 7（任一容器挂都影响可用性）；参考规格 **4 核 / 16 GiB / 100 GiB**（8 GiB 大概率 OOM，笔记本建议只做验证）；镜像合计约 **980 MB** 压缩（ClickHouse 267、Web 235、Worker 173、Postgres 167、MinIO 64、Redis 44、Gateway 28）；web 就绪 2–3 分钟，健康检查要轮询别固定 sleep；**无默认账号**、**无内置备份**（要自己备 Postgres + ClickHouse + MinIO 三份）；升级 `docker compose up -d --pull always`，注意 background migrations 可能延后完成。镜像体积 ≠ 运行时内存。

**Cloud 按 unit 计费**，unit 与实际写入 observation 数挂钩——一个多步 Agent 的单次请求会拆成多个 unit，**按 trace 数估成本会系统性低估**。

| 方案 | 月费 | 含用量 | 保留 | 用户数 / 限流 |
|---|---|---|---|---|
| Hobby | $0 | 5 万 units | 30 天 | 2；摄取 1,000 请求/分钟，API 30 请求/分钟 |
| Core | $29 | 10 万 units，超额 $8/10 万 | 90 天 | 不限；摄取 4,000 请求/分钟 |
| Pro | $199 | 10 万 units，超额同上 | 3 年 | 不限；摄取 20,000 请求/分钟；SOC2/ISO27001、HIPAA 区域 |
| Teams 附加 / Enterprise | +$300 / $2,499 起 | 10 万 units | 3 年 | SSO、RBAC / 审计日志、SCIM、SLA |

```text
月 observation 数 = 日请求数 × 平均每请求 observation 数 × 30
例：2,000 × 6 × 30 = 36 万 units → 费用 = 29 + ceil(26/10)×8 = 53 美元/月
```

**lite 的独特价值**：Python 包注册两个 pytest fixture——`langfuse_lite`（临时库服务实例）与 `langfuse_lite_env`（自动设 `LANGFUSE_*`，测试里用这个）；CLI 的 `observations / tree / runs / compare / sql / export` 全支持 `--json`，天然适合 CI 断言；检测到 `CI` 环境变量即关闭遥测。

```python
def test_my_agent(langfuse_lite_env):     # LANGFUSE_* 已自动设置
    run_my_agent()                        # 内部用 @observe 正常埋点
    assert "my-agent" in langfuse_lite_env.cli("observations", "--json")   # 读回证据
```

**结构断言优于内容断言**——检查 trace 里必须出现关键步骤（`langfuse-lite tree $TRACE_ID --json` 后断言 `retrieve` 在 observation 名单里），比断言自然语言稳定一个数量级，且不带裁判主观性。

> [!gap] 源文 §0-2 口径不一致
> 小节标题写「三层地图」，图内实际列了**四层**（应用层 / 架构层 / 模型层 / 定位层）。按图为准，应为四层。

## 五、功能拆解：追踪、提示词、评测、实验、监控

| 埋点方式 | 写法 | 适用 | 代价 |
|---|---|---|---|
| 装饰器 | `@observe()` | 函数级、快速覆盖 | 参数需可序列化；大对象要关 IO 捕获 |
| 上下文管理器 | `with start_as_current_observation(...)` | 精确控制 name / type / model | 侵入稍多 |
| 手动 API | `create_score(...)` 等低层调用 | 跨进程、异步、离线补数据 | 自己管 id 与上下文 |
| OTel / 网关代理 | OTLP → `/api/public/otel/v1/traces`；或经 AI Gateway / LiteLLM 代理 | 已有 OTel 体系（Java/Go）；完全不想改业务代码 | 需懂 OTel 语义约定；网关只拿请求级信息 |

```python
from langfuse import get_client, observe, propagate_attributes
langfuse = get_client()

@observe(name="pipeline")
def pipeline(user_id: str, session_id: str):
    with propagate_attributes(user_id=user_id, session_id=session_id,
                              version="v1.2.0", environment="staging",
                              metadata={"skill": "ai-api-autotest"}):
        return step_one()

langfuse.flush()   # 短生命周期程序（脚本 / CI）必须显式 flush，否则退出丢事件
```

**埋点验收标准不是「有数据」而是「维度齐全」**：每条 trace 至少带 `version + environment + user_id/session_id（如适用）+ 业务标签`。缺 version 就无法回答「这次质量下降是哪个版本引入的」。**提示词版本必须进 trace 标签**——`prompt.version` 塞进 `propagate_attributes(version=...)`，才能把「提示词治理」与「质量归因」打通；否则评测变差时无法区分是模型、代码还是提示词变了。Prompt 能力还包括标签灰度（production/staging）、客户端缓存（近乎零延迟）、Playground 试跑、片段组合。

**三种评测手段的成本与可信度正好相反**：

| 手段 | 成本 | 稳定性 | 适合判定 | 不适合 |
|---|---|---|---|---|
| 代码评估器 | 极低 | 100% 可复现 | 格式/JSON Schema/关键词/长度/正则/数值范围/工具是否被调用 | 语义正确性、语气 |
| LLM-as-a-Judge | 中 | 有波动，需校准 | 忠实度、相关性、语气、符合评分细则 | 精确数值、必须确定的规则 |
| 人工标注 | 高 | 高但主观 | 黄金集标注、争议样本仲裁 | 全量回归 |

**四条实战纪律**：① 先用代码评估器拦掉所有「能确定性判断的」，成本降一个数量级；② 裁判必须校准——30–50 条人工标注算一致率（Cohen's kappa 或简单一致率），**低于 0.7 不能做门禁**；③ 裁判提示词固定版本，且自身也当被测对象；④ 分数必须可追溯，`comment` 里放判据摘要，否则三个月后没人知道 0.8 是怎么来的。

**Datasets & Experiments**：样本三要素 `input` / `expected_output`（可选）/ `metadata`（难度、来源、标签）；task 签名固定 `def task(*, item, **kwargs)`；评估器分 item 级（每条打分）与 run 级（聚合，如平均准确率）；`max_concurrency` 跑大批量必须设，否则打爆模型配额；run 之间可逐条对比「哪几条变好/变差」。托管数据集可在 UI 维护，样本增删不改代码。

```python
def task(*, item, **kwargs):
    resp = OpenAI().chat.completions.create(
        model="gpt-4.1", messages=[{"role": "user", "content": item["input"]}])
    return resp.choices[0].message.content

def contains_expected(*, input, output, expected_output, **kwargs):
    ok = bool(expected_output) and expected_output.lower() in (output or "").lower()
    return Evaluation(name="contains_expected", value=1.0 if ok else 0.0)

result = langfuse.run_experiment(
    name="退货政策问答回归", task=task,
    data=[{"input": "退货政策是几天？", "expected_output": "7 天"}],
    evaluators=[contains_expected], run_evaluators=[avg_contains], max_concurrency=3)
```

**Metrics / 看板 / 告警**：Metrics API v2 提供按维度聚合数值，**有独立限流（Hobby 100 请求/天）**，别在循环里调；看板维度取决于埋点质量；告警阈值要基于基线不是拍脑袋。**没验证过触发的告警等于没有告警**——故意造一条低分 trace，确认能触发、能送达、能恢复。

**加分能力**：AI Gateway（beta，改 base_url 即拿全量流量，适合接手遗留系统）、Halo（跨大量 observation 检索）、MCP 支持（让 Agent 自查质量数据）、**Topics**（HDBSCAN 对 trace 主题聚类，从海量失败样本自动归类）、Code Evaluators（平台侧跑确定性评估器）、Human Annotation Queues、数据脱敏（PII 不能进观测库）。

## 六、横向对比：四条路线、十一个工具

```text
① 追踪/评测平台  Langfuse · LangSmith · Braintrust · Arize Phoenix/AX · Opik · W&B Weave · MLflow
② 网关          Helicone · Portkey · LiteLLM · Langfuse AI Gateway(beta)
③ 评测 CLI/框架  Promptfoo · RAGAS · TruLens · DeepEval
④ APM 扩展      Datadog LLM Observability · New Relic AI Monitoring
```

**跨阵营比功能是无效对比**：「线上这条回答为什么变差」→ ①；「多模型怎么路由/省钱/限流」→ ②；「发版前跑 300 条断言不过就阻断」→ ③（或 ① 的实验能力）；「AI 调用要和现有 APM/告警/值班打通」→ ④。真实团队最常见的是混合组合：**Promptfoo 做 CI 门禁 + Langfuse 做线上追踪与分数趋势 + 现有 APM 管基础设施**。

| 开源工具 | 许可证 | 强项 | 弱项 |
|---|---|---|---|
| **Langfuse** | **MIT**（核心），EE 另计 | 闭环完整、OTel 原生、生态最大 | 资源开销大，自建要运维四件存储 |
| **Arize Phoenix** | **ELv2**（源码可用，非 OSI） | 评测原语最全，RAG/漂移分析强 | ELv2 限制作为托管服务；生产要迁 AX |
| **Opik**（Comet） | **Apache-2.0** | 许可证最宽松，云档便宜（Pro $19） | 生态与集成少于 Langfuse |
| **Helicone** | 开源（网关型） | 改 base_url 即接入，成本/缓存/限流现成 | 语义浅；2026 年被 Mintlify 收购后转维护模式 |
| **Promptfoo** | **MIT** | CI 原生、YAML 即代码、红队独一档 | 不是追踪后端，无长期存储/看板 |

> [!warning] 许可证三个坑
> ① **ELv2 ≠ 开源**：Phoenix 属「源码可用」，限制「作为托管服务提供给第三方」，做对外 SaaS 有风险；② **「核心 MIT + EE 收费」是主流模式**（Langfuse 即如此），选型要确认所需功能是否落在 EE 区；③ **收购会改变治理**：Promptfoo 2026-03 被 OpenAI 收购（承诺保持 MIT）、Helicone 转维护模式——**开源承诺看半年后的仓库活跃度，不看公告**。

| 闭源工具 | 免费档 | 付费档 | 自托管 | 主要限制 |
|---|---|---|---|---|
| **LangSmith** | Developer $0，1 席，5,000 trace/月，14 天 | Plus **$39/席/月**，含 1 万 trace，超额约 $5/千 trace | **仅 Enterprise** | 席位 + 按量双重计费 |
| **Braintrust** | Starter $0，1 GB / 1 万 score | Pro **$249/月** | 企业混合 | 计量单位 GB/score，成本难预估 |
| **Datadog LLM Obs.** | 试用 | **$160/月起**（首 10 万 LLM span） | ❌ | 按 span 计费，量大迅速昂贵 |
| **Portkey** | Developer 免费 | Production **$49/月** | 企业 | 观测浅，偏网关（MLflow、Lunary、Arize AX 详见源文） |

**同量级成本换算（100 万 units/trace 级 + 5 人，美元/月）**：LangSmith = 5×$39 + (1,000,000−10,000)×$0.005 = 195 + 4,950 ≈ **$5,145**；Langfuse Cloud Core = 29 + 9×8 = **$101**，差距约 50 倍。随用量增长：Langfuse 标准版 29/61/101/421（10 万/50 万/100 万/500 万），专业版 199/231/271/591，LangSmith 645/2,645/5,145/25,145。结论不是「LangSmith 不值」，而是**按 trace 计费的 SaaS 规模化后成本会失控**——这正是自托管存在的经济理由。

**选型决策树**：数据不能出内网 → 要一站式选 Langfuse 自托管（4C16G 起），只要 CI 门禁选 Promptfoo（零基础设施）；已深度用 LangChain/LangGraph → LangSmith（集成成本最低）；评测是核心诉求 → 预算足选 Braintrust，要开源选 Opik（Apache-2.0）或 Phoenix（注意 ELv2）；已有 Datadog 体系 → Datadog（联动价值 > 单点功能）；只想看谁在烧钱 → Helicone/Portkey。原则：**先排除再选优**（合规砍一批、生态砍一批、剩下比价），不为「未来可能用到」上重方案。产出物应是**决策记录 + 复核日期**（ADR 风格），功能表半年就过期。

## 七、对测试开发的三层价值

**第一层·当工具用**：给 AI 接口自动化加「可回看的证据层」——pytest 通过率 → 每次调用的 prompt/输出/token/耗时/成本；用例编号 → trace 上的 version/environment/skill 标签；报告截图 → 可检索历史 trace；人工挑样本 → Topics 聚类。验收标准：任取一条历史失败用例，30 秒内答出「调了几次模型、每次 IO、花了多少 token、哪一步失败」。

**第二层·当评测基础设施**：把 AI 输出质量变成可门禁的数值。

| 层 | 判据 | 稳定性 | 门槛 |
|---|---|---|---|
| L1 结构 | 关键步骤是否出现（检索/校验/重试） | 极高 | 必须 100% |
| L2 格式 | JSON Schema / 正则 / 长度 / 必需字段 | 极高 | 必须 100% |
| L3 规则 | 业务关键词、数值范围、引用可追溯 | 高 | ≥95% |
| L4 语义 | LLM 裁判分（忠实度、相关性） | 中 | ≥基线，且不许单条劣化 |
| L5 人工 | 每周抽检 20 条 | 高 | 校准用，不做门禁 |

```python
def assert_no_regression(new_scores: dict, baseline: dict, tol: float = 0.02):
    regressions = [k for k, v in new_scores.items() if k in baseline and v < baseline[k] - tol]
    assert not regressions, f"出现劣化样本：{regressions}"
    avg_new = sum(new_scores.values()) / len(new_scores)
    avg_base = sum(baseline.values()) / len(baseline)
    assert avg_new >= avg_base - tol, f"均值下降：{avg_base:.3f} → {avg_new:.3f}"
```

> [!key-insight] 平均分不降 ≠ 没劣化
> 100 条里 3 条从 1.0 掉到 0.2、同时 3 条从 0.2 涨到 1.0，均值不变但产品明显变差。**单条劣化检测必须单独做一层**——这是 AI 回归与传统回归最大的指标设计差异。门禁四层组合：代码评估器（0 容忍）+ 结构断言（关键步骤必现）+ LLM 裁判（阈值允许波动）+ 人工抽检（每周 20 条校准裁判）。

**第三层·当架构范本**：Web/Worker 分离→读写分离；事件先落 S3→缓冲写入；队列只传引用→消息瘦身；密钥/提示词缓存→热点缓存；ClickHouse 宽表→预聚合；OTel→标准先行；Dataset/Run/Score→测试数据资产化。证明架构能力的方式是**说得出取舍**：「用 ClickHouse 是因为单表上亿行还要按时间聚合，代价是不能高频更新，所以元数据仍在 MySQL」。

**反模式**：替代测试管理平台（没有用例/缺陷/需求模型）、把 lite 当团队服务、所有调用都标 generation（污染成本统计）、一上来就 K8s 高可用（3 人维护不了）、只看平均分、全量数据进观测库（成本 + 合规风险）。任何可观测方案先写**数据分级**：哪些留原文（复现）、哪些脱敏（PII）、哪些只留摘要、保留多久。

## 八、落地路线：三层接入与四周排期

```text
第 3 层  回归与门禁（每周发版）  Dataset + run_experiment + 「不许劣化」断言 + CI 阻断
第 2 层  断言层（每次执行）      结构断言（关键步骤必现）+ 格式断言（Schema）+ 分数写入
第 1 层  埋点层（先上线）        @observe 包住生成/执行函数 + propagate_attributes 打版本标签
```

第 1 层必须**零行为变更**（只加装饰器，可随时回滚）；第 2 层收益最大（结构断言能拦住「模型没调工具就瞎编」）；第 3 层才需要数据集（样本从失败 trace 里挑，不要凭空造）。

```python
# tests/conftest.py：本地用 lite fixture，CI 用环境变量指向自托管/云
@pytest.fixture(scope="session", autouse=True)
def _langfuse_env():
    if os.getenv("LANGFUSE_BASE_URL"):
        yield; return
    pytest.importorskip("langfuse_lite")
    from langfuse_lite import serve
    with serve() as env:                  # 自动分配端口 + 临时数据库
        os.environ.update(env); yield

# tests/observability/trace_helpers.py：断言 → 分数；失败分支也要 flush
def score(span, name, ok, comment=""):
    span.score_trace(name=name, value=1 if ok else 0, data_type="BOOLEAN", comment=comment[:200])
```

目录建议：`tests/conftest.py`、`tests/observability/{trace_helpers,evaluators}.py`、`tests/test_generate_case.py`、`tests/regression/test_dataset_regression.py`。**每周都要做反向验证**——断言加了不代表有效，必须构造一次失败确认它能红，没有反向验证的门禁只是装饰。

| 周 | 目标 | 交付物 | 验收 |
|---|---|---|---|
| 1 | 跑通链路 | lite 起服务 + 5 条用例带 trace | 能看到 trace 树与 token |
| 2 | 结构断言 | `trace_helpers.py` + 3 条结构断言用例 | 故意破坏一步，用例必须失败 |
| 3 | 数据集回归 | 20 条样本 + `run_experiment` + 劣化检测 | 两版提示词跑出可对比的 run |
| 4 | 自托管与门禁 | Compose 部署 + CI 接入 + 技术方案文档 | 六条部署验收全过 + CI 能阻断 |

## 九、面试考点与验收清单

| 考点 | 一句话答案 | 深挖点 |
|---|---|---|
| Langfuse 是什么 | 开源 LLM 工程平台：追踪 + 评测 + 提示词，OTel 底座，MIT | 与 APM、测试管理平台的边界 |
| Trace 与 Observation | Trace 是调用树，Observation 是节点（span/generation/event） | generation 才带 token 与成本 |
| 为什么用 ClickHouse | 写多读少、按时间聚合、字段宽；列存 + 高压缩 + 向量化 | 代价：更新弱，元数据留 Postgres |
| 「先落 S3 再入库」解决什么 | 数据库抖动/高峰不丢数据，可重放 | 队列只传引用 |
| 怎么统计成本 | 标 generation + 取 usage + 价格表 + 按维度聚合 | 多步 Agent 会放大 unit 数 |
| 三种评测手段 | 代码评估器（确定）/ LLM 裁判（语义）/ 人工（校准） | 裁判一致率 <0.7 不能做门禁 |
| 怎么防回归劣化 | 数据集 + run + 单条劣化检测 + 均值双指标 | 「均值不降」会掩盖劣化 |
| 自托管门槛 | 7 容器、4C16G/100G、无默认账号、无内置备份 | 生产要 K8s 或云方案 |
| 许可证风险 | 核心 MIT + EE 功能墙；Phoenix 是 ELv2 | 收购后治理变化看仓库活跃度 |

**部署验收六条**：① 健康检查返回 OK；② 能创建项目与密钥；③ 上报后 UI 能看到 trace；④ 停掉 ClickHouse 后上报不报错、重启能补数据（验证 S3 缓冲）；⑤ 重启容器数据不丢（验证 volume）；⑥ 首用户创建流程走通。六条全过才算「这套东西我能自己维护」。

**面试五段式框架**：① 观测（每条请求有 trace，按 observation 分层记录检索/生成/工具调用，带 version + environment 可切片）；② 断言（代码评估器做确定性判断，语义交经 50 条人工标注校准到 0.8 以上的裁判）；③ 回归（数据集 + experiment，门禁双指标：均值不低基线且不许单条劣化超阈值）；④ 兜底（线上采样 10% 完整 IO 捕获并脱敏，异常样本进标注队列，聚类后补进数据集）；⑤ 取舍（观测平台不承担测试管理，自托管换数据不出域，代价是维护四件存储，先单机再谈高可用）。框架的好用之处是**把「工具名」换成「能力名」**。

> [!gap] 源文版本口径混用
> 附录 B.1 写「Python SDK Overview（**v5**，需服务端 ≥ v4.59.0）」，链接路径却是 `sdk-v3`；正文 §2-1 又以「**v4** 起 trace 级 IO 弃用」为口径。SDK 版本（v5）与服务端版本（v4.x）应分别标明。

## 🔗 关联文档

- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI 产品测试进阶路线（进阶版）]] — 方法论框架，本文为其提供「工具实现」
- [[wiki/软件测试学习资料/13_AI产品测试方法论学习资料|AI 产品测试方法论]] — 评测维度与 badcase 分类的上位方法论
- [[wiki/软件测试学习资料/AI Agent与Skill测评方案及落地实践|AI Agent 与 Skill 测评方案]] — Agent 侧测评方案，与本文的结构断言、评分分层互补
- [[wiki/软件测试学习资料/10_RAG测试必背学习资料|RAG 测试必背]] — RAG 场景评测指标，对应本文 observation 分层打点
- [[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]] — token、采样、上下文等前置概念，本文不重复
- [[wiki/AI相关学习资料/index|AI 相关学习资料索引]] — 本目录全部笔记入口

## 📎 源文件

- `.raw/AI相关学习资料/Langfuse开源LLM可观测平台学习资料.md`

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI产品测试进阶路线与面试考点-进阶版]] — 标签关联：AI测试
- [[wiki/软件测试学习资料/13_AI产品测试方法论学习资料|13_AI产品测试方法论学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/大模型必学基础知识|大模型必学基础知识]] — 同目录知识群
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点|AI产品测试进阶路线与面试考点]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — 标签关联：AI测试
- [[wiki/实体/Langfuse|Langfuse]] — UI自动化主题关联
- [[wiki/软件测试学习资料/10_RAG测试必背学习资料|10_RAG测试必背学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值|DeepInfer推理框架深度分析与AI测试价值]] — 标签关联：AI测试
<!-- AUTO-LINK-INDEX:END -->
