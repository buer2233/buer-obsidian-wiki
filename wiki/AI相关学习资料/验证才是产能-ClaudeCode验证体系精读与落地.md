---
type: note
title: "验证才是产能：Claude Code 验证体系精读与落地"
source: ".raw/AI相关学习资料/验证才是产能-ClaudeCode验证体系精读与落地.html"
created: 2026-12-02
updated: 2026-12-02
tags:
  - ClaudeCode
  - 验证体系
  - 测试左移
  - AI测试
  - 工程效能
  - 面试考点
status: live
related:
  - "[[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]]"
  - "[[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]]"
  - "[[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]]"
  - "[[wiki/软件测试学习资料/15_AI接口自动化SKILL系统学习资料|15_AI 接口自动化 SKILL]]"
  - "[[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比]]"
  - "[[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI 产品测试进阶路线（进阶版）]]"
---

# 验证才是产能：Claude Code 验证体系精读与落地

> **一句话定义**：验证回路（verification loop）不是「多写几个测试」，而是**让每一次改动自带证据**的能力。有了它，才能把工作并行地委托出去；没有它，一次只能跑一两个 agent，因为每个结果都得人自己看一眼——**验证能力决定了你可以委托多少工作**。

**核心命题**：Claude Code 团队约 **90%** 的代码由 Claude 写与审，能同时跑几十上百个 Claude，靠的不是模型更强，而是给每个改动配了一套**难以糊弄的判据**。原文讲的不是「怎么写出更好的用例」，而是「怎么设计一个让糊弄成本极高、让通过等于真的对的判据系统」——测试由此从产出物变成**产能基础设施**。

> **时效说明**：本文基于源文写作时间 **2026-11-18**（原文 Addy Osmani，2026-11-16）整理；文中数字与团队实践会随版本演进，引用时请回溯原文。

## 一、三个数字与全文判词

| 数字 | 原文表述 | 真正在说明什么 |
|---|---|---|
| ~90% | 团队绝大部分代码由 Claude 写并评审 | **规模前提**。不是「我们很会用 AI」，而是在这个规模下靠人读 diff 已不可能 |
| +10 pt | 独立 grader 按 rubric 检查产出，比标准提示循环成功率最多高 10 个百分点，最难题收益最大 | 「换一个判据者」比「把提示词写得更长」有效；越难的问题越吃判据质量 |
| 1-2 → 数十 | 无验证回路时只能同时跑一两个 Claude，有回路后可跑几十上百个 | 验证回路是**产能的乘数**，不是质量附加项 |

原文最「工程」的一句推论：过去验证很贵（写测试、跑基准、真跑端到端），现在向 agent 索要这些变得很便宜——agent 能生成测试、基准与规格，而一旦生成，它们就变成软件，可反复高频执行，几乎不再消耗 token。翻译成一句话：**一次性生成成本 → 长期零边际执行成本**。

> [!key-insight] 判据强度的自我证据
> 同一周、同样 5 道选择题：11-11 批 100%（四选一，认得出来即可），11-16 批 40%（同样四选一，但考「浮点表示 / conftest 加载与解析 / 幂等判据」）。分数暴跌不是知识量变了，是**判据强度**变了——这与原文「单测能通过而功能仍然坏掉」是同一枚硬币的两面。

另一条容易被当成类比、实则定义整篇的原则：把验证体系想成**烟雾报警器**——① 装在会着火的地方（判据对准真实失败模式）；② 安装位置由住户定，且报警器不能被纵火者拆掉（**检查不能被被测改动修改**）；③ 每年按真实火警校验灵不灵，太灵敏就下调、太迟钝就上调，但调到「再调就是在迎合测试」就该停。

## 二、三条必须先避开的反模式

| 反模式 | 原文判断 | 典型现场 | 正确做法 |
|---|---|---|---|
| **判据不稳定（flaky）** | 「测试是 flaky 的，你会训练 agent 去重跑它，而不是去修失败的代码」 | 用 sleep / 重试直到变绿；等于亲手训练出一个「重跑主义者」 | 不许 skip、不许加 sleep、不许重试到通过；找不到根因就**删掉这条测试并写下原因** |
| **判据太慢** | 「测试慢，agent 就会在一批里少跑测试，导致定位问题变难」 | 全量回归十几分钟，AI 在会话里根本不主动跑，验证形同虚设 | 按「改动影响面」切最小回归集，并给时长预算 |
| **重测试跑错时点** | 「更重的测试最好部署在你提交改动之前」 | 重测试放在 CI 定时任务里 = 放在「提交之后」，反馈延迟几十分钟 | lint / 单测 / 冒烟前置到本地，重测试卡在提交前，CI 只做兜底 |

一句话记住：**任何可以「重试到通过」的门禁，最终都会退化成「重试到通过」。** 覆盖率门禁如果是「跑两次取高的那次」，它和没有门禁是一样的。

## 三、三类值得投入的测试：判据强度阶梯

原文认为只有三类测试值得重点投入。关键不是「三类都写」，而是它们**各自防御不同的失败模式**：E2E 防「功能根本不能用」，性质测试防「想不到的输入」，差分测试防「迁移悄悄改变了行为」。

![单元测试失败 vs 端到端测试失败](../../_attachments/images/AI相关学习资料/验证才是产能/01-单元测试失败vs端到端测试失败-claudedev.png)

*图：原文 FIG A。左侧单测失败只告诉你「超时 30 秒」（Shooting blind. No step, no trace.）；右侧 E2E 失败告诉你是哪一步失败（Checkout）、为什么失败（Place order 按钮一直是禁用态，因为支付表单没加载出来），还附截图。这就是「能说清哪坏了」与「只说坏了」的差距——判据能否驱动修复的分界线。*

### 3.1 E2E：价值在判据，不在覆盖

E2E 走真实用户流程（加购物车 → 结算 → 确认页）。原文给的理由不是「覆盖广」，而是**难以糊弄**（difficult to fool）：整个功能要么能用要么不能用，没有中间地带，且有确定的完成判据（definitive done criteria）。单测可以通过而功能是坏的，因为**被测者与判据者都没理解完整任务**。

给 agent「手脚和眼睛」的办法：用一个 skill 把「启动 → 驱动 → 检查」固化下来（CDP、模拟器或 API harness）。而**功能地图（feature map）本身就是现成的评分表**——按用户视角列出功能，带路径、快捷键、选择器、预期结果，这四样合起来就是可判分的 rubric。落地形态是一份机器可读的 yaml：`user_path` 写步骤、`selectors` 写选择器、`expected` 写可判定的预期、`evidence` 指定截图 / DOM 快照 / 关键请求响应，**同一份文件同时是测试用例、判分表和证据清单**。关键收益不是「AI+UI 与 Selenium 二选一」，而是**判据复用**：同一份 rubric 可同时喂给 Selenium（确定性回归）与 browser-use（探索）。判据在，工具无所谓；判据不在，换什么工具都要靠人看。

### 3.2 Property 测试：从「我想得到的错」到「生成我想不到的错」

先写一条你认为不可能失败的陈述（性质），再用测试库生成成千上万个输入试图推翻它。价值在**消偏**：边缘用例不是由「写这段代码的同一个脑子」想出来的。

| 性质类型 | 含义 | 典型场景 |
|---|---|---|
| **往返** round-trip | 编码后再解码应得回原值；解析与序列化同理 | 表单 JSON 导出/导入、用例 YAML ↔ DB 模型 |
| **不变量** invariant | 永远为真的事实，如「余额不能为负」 | 退款不超过实付、折扣后金额 ≥ 0、库存不为负 |
| **幂等** idempotency | 同一动作做两次 = 做一次 | 重复提交订单、重复触发审批、迁移脚本重跑 |
| **等价** equivalence | 优化后代码与朴素但正确的实现结果一致 | 批量查询 vs 逐条查询、ORM vs 手写 SQL |

两个容易被忽略的适用条件：**重写时特别有用**（规格已从生产行为漂移、文档不可信时，性质比规格更可信）；以及**它与 flaky 的关系是反的**——每次随机种子不同，但失败时 Hypothesis 会给出可复现的最小反例，所以不是「随机 = 不稳定」。

```python
from decimal import Decimal
import pytest
from hypothesis import given, strategies as st
from app.pricing import apply_coupon, apply_coupon_batch, refund

# 只生成业务上合法的金额，否则 -1e300 这类输入会把性质测试变成噪音制造机
Money = st.decimals(min_value=Decimal("0.00"), max_value=Decimal("1000000.00"),
                    places=2, allow_nan=False, allow_infinity=False)
Rate = st.decimals(min_value=Decimal("0.00"), max_value=Decimal("1.00"),
                   places=2, allow_nan=False, allow_infinity=False)

class TestMoneyProperties:
    @given(Money, Rate)                       # 性质 1（不变量）：折扣后金额不会变负
    def test_amount_never_negative(self, amount, rate):
        assert apply_coupon(amount, rate) >= Decimal("0.00")

    @given(Money, Money)                      # 性质 2：退款不超过实付；非法输入必须报错而非截断
    def test_refund_not_exceed_paid(self, paid, refunded):
        if refunded > paid:
            with pytest.raises(ValueError):
                refund(paid, refunded)
        else:
            assert refund(paid, refunded) <= paid

    @given(st.lists(Money, min_size=1, max_size=20), Rate)   # 性质 3（等价）：批量 == 逐条
    def test_batch_equals_loop(self, amounts, rate):
        assert apply_coupon_batch(amounts, rate) == [apply_coupon(a, rate) for a in amounts]
```

两条硬提醒：**金额全程用 Decimal**，浮点比较走 `Decimal` 或 `pytest.approx(rel=1e-9)`，不能直接 `==`；**strategies 要收窄到业务合法域**，否则无意义输入会让失败率变成噪音，最后又回到「重跑一下」。

幂等还要有**反向性质**——只测「同键只建一条」，一个永远返回同一张订单的 bug 也能通过：

```python
@settings(deadline=None, max_examples=30)   # 接口用例常超默认 200ms，显式关掉而不是重跑掩盖
@given(IDEM_KEY)
def test_create_order_is_idempotent(api, idem_key):
    payload = {"sku": "A1", "qty": 1}
    r1 = api.post("/orders", json=payload, headers={"Idempotency-Key": idem_key})
    r2 = api.post("/orders", json=payload, headers={"Idempotency-Key": idem_key})
    assert r1.status_code == 201
    assert r2.status_code in (200, 201)          # 幂等命中的常见两种返回
    assert r1.json()["id"] == r2.json()["id"]    # 同一个业务实体
    assert api.count_orders(sku="A1", key=idem_key) == 1

@given(IDEM_KEY, st.integers(min_value=1, max_value=5))
def test_different_key_creates_new_order(api, idem_key, qty):
    """反向性质：不同幂等键必须产生新订单，否则是把幂等做成了「全局去重」。"""
    api.post("/orders", json={"sku": "B1", "qty": qty}, headers={"Idempotency-Key": idem_key})
    api.post("/orders", json={"sku": "B1", "qty": qty}, headers={"Idempotency-Key": idem_key + "x"})
    assert api.count_orders(sku="B1", key=idem_key) == 2
```

定位要清楚：性质测试是**在你写具体用例之前先保证底层不变量成立**，失败信息是反例不是业务语义，不能替代业务用例。

### 3.3 Differential 测试：老系统就是标准答案

把同一批输入同时喂给老系统与新系统，结果不同就是 bug 或破坏性变更。最适合大规模迁移——低代码平台版本升级、接口重构、Selenium 迁 Playwright、手工用例迁 pytest。**迁移靠的是 oracle（标准答案），不是靠补用例**：老系统本身就是一份免费、覆盖了数年真实流量的标准答案。

```python
APPROVED_DIFFS = {   # 已批准差异：路径 + 理由（理由这一列是给半年后的自己和评审看的）
    ("order_price", "currency"): "v2 新增 currency 字段（老系统硬编码 CNY），见 REQ-2311",
    ("order_price", "rounding"): "v2 改为银行家舍入，见 BUG-8821 决议",
}
NOISE = [(re.compile(r'"trace_id":"[^"]*"'), '"trace_id":"<X>"'),
         (re.compile(r'"created_at":"[^"]*"'), '"created_at":"<T>"'),
         (re.compile(r'"id":\d+'), '"id":0'),
         (re.compile(r"\s+"), " ")]           # 原文点名：抹空白

def test_v2_matches_v1(payload):
    old, new = normalize(legacy_pricing(payload)), normalize(pricing_v2(payload))
    unexpected = {p for p in diff_paths(old, new)
                  if (p.split(".")[0], p.split(".")[-1]) not in APPROVED_DIFFS}
    assert not unexpected, f"未批准的差异：{sorted(unexpected)}"
```

收益全在两个工程细节上，代码本身十行就够：**归一化**（抹掉空白、时间戳、自增 ID、trace-id、浮点尾差、字段顺序）与**已批准变更清单**（否则每跑一次都在解释同一批「预期内的不同」，最后没人看报告）。输入优先用生产流量采样——它能带来你永远想不出的真实组合。

## 四、七条团队做法 → 七项改造

| # | 原文做法 | 要解决的痛点 | 改造动作 | 优先级 |
|---|---|---|---|---|
| 1 | 验证 = 真的把改动跑起来，写一个 verify skill | 「测试通过」不等于「功能可用」；起环境的知识散在人脑里 | 仓库内 `.claude/skills/verify/`，与代码同放 | P0 |
| 2 | 失败的检查才需要人，3 轮修不好就停 | AI 无限自修 → token 黑洞 / 越改越乱 | 硬规则 3 轮止损，报告输出「已尝试 N 轮」 | P0 |
| 3 | 代码 owner 自己写检查，并说明「为什么拉人」 | 检查项与业务风险脱节，报警没人认领 | 每个 conftest / 公共断言写 owner + 拦截理由 | P1 |
| 4 | 检查由 diff 触发（39 条清单每次只命中 3-10 条） | 清单越写越长，最后没人读 | 每条规则加 trigger 字段，按 diff 命中 | P0 |
| 5 | 一个 reviewer，多轮推进，不叠加更贵的 reviewer | 堆脚本 = 堆噪音；每轮从零重查 = 浪费 | 门禁分轮，第 2 轮只查遗留 + 新增风险 | P2 |
| 6 | 改动不能修改判定它的检查 | AI 改断言让测试变绿 | 受保护路径 + 门禁读基线版本 | P0 |
| 7 | 新门禁先用观察模式 | 一刀切上线 → 误拦 → 被绕过 → 彻底失效 | off / observe / enforce 三态灰度 | P1 |

### 4.1 verify skill：把「跑起来」沉淀成资产

原文要求把「怎么启动模拟器 / 怎么把应用跑起来」写成叫 verify 的 skill，放在仓库 `.claude/skills/` 里，尽量靠近相关代码，需要几个就放几个，然后投入精力让它**又快又稳**——因为它是你的冒烟测试骨架。写在提示词里则意味着：换模块要重新描述、别人用不了、不能被版本管理/ review / 测试。

```markdown
---
name: verify
description: 在提交任何改动前，用最小代价证明这次改动是可用的。
---
# 目标
用 ≤90 秒给出「这次改动可用/不可用」的结论，并留下证据。
# 步骤（严格按顺序，任一步失败即停）
1. 确认改动范围：git diff --name-only origin/master...HEAD
   若只改 tests/ 跳到第 3 步；若改了 conftest.py 额外执行第 4 步。
2. 起环境 + 健康检查（≤20s）：pytest tests/smoke -q --timeout=20
   健康检查失败 = 环境问题，不要继续跑业务用例。
3. 最小范围回归（只跑受影响用例，禁止全量）：
   影响面 = 被改文件的 import 反向依赖 + 同模块 tests/
4. conftest 变更专项：显式断言 fixture 作用域与就近覆盖关系。
5. 落证据：pytest 尾 30 行 + 完整 traceback + 耗时 → .verify/<git-sha>.log
# 硬规则
- 不许 -k 缩小到只跑改的那一条（最小范围 ≠ 单条）；不许 --reruns。
- 不许改断言让它通过 —— 断言与 conftest 属于受保护路径。
- 连续 3 轮修不好 → 停止，输出「已尝试 N 轮 + 每轮失败点」，交人。
```

为什么硬规则必须写进文件：它们对应「重试到通过 / 缩小范围假装通过 / 改断言」这几类坏习惯——写进文件才有约束力，写在记忆里没有。

### 4.2 39 条清单压缩成「diff 触发」

原文的解法：维护一份 39 项可靠性清单，每项都有**一个能从 diff 读出来的触发条件、一个检查项、以及背后的故障单或 PR**；Claude 读 diff，只检查触发条件命中的那些项（通常 3 到 10 项）——**于是没有人需要记住过去的每一次故障**。

| ID | trigger（从 diff 可判） | check（具体动作） |
|---|---|---|
| R03 | diff 出现 `assert` 且同一行有 `float` / `round(` / 金额字段名 | 是否用 `Decimal` 或 `pytest.approx(rel=1e-9)`；有无边界值 0.00 / 0.01 / 999999.99 |
| R04 | diff 命中 `conftest.py`，或新增 `@pytest.fixture` | 作用域（function/class/module/session）与就近覆盖是否显式声明；有无同名冲突 |
| R07 | diff 涉及 POST/PUT/DELETE，或参数含 `key` / `submit` / `approve` | 幂等键是否落库；是否断言「重复提交只产生一条」；反向是否断言「不同键产生新记录」 |
| R09 | diff 新增 `def` 且含 `sort(` / `key=` / 循环去重 | 有没有 `return`；有没有至少 1 个 `assert`；空输入 / 单元素 / 全重复三个边界 |
| R11 | diff 涉及 `conftest.py`、`--fixtures`、`scope=`、`params=` | fixture 的加载顺序 vs 解析顺序能否各举一个反例 |

清单也会腐化，需要三条清理规则：连续 3 次触发但从未拦到真问题 → 降级为观察项；连续 2 个月未被任何 diff 命中 → 移入冷清单，季度复查；被误拦 2 次 → 修 trigger 表达式，而不是直接关掉。

### 4.3 让改动无法修改判定它的检查（最重要的一条）

原文很硬：**如果一个改动能修改判定它的检查，那这个检查就是坏的。** 做法是 Code Review 只从基线/默认分支读 `REVIEW.md`，永远不从 PR 的改动里读；门禁规则放在改动无法修改的分支上。**原则靠自觉，机制靠权限。** 落地即三件事：`conftest.py`、`pytest.ini`、`scripts/assert_helpers.py`、`scripts/commit_gate.py`、`.github/workflows/**` 全部写进 `CODEOWNERS` 且 AI/自动化无写权限（用例文件可写，但合并必须人审）；CI 里执行 `git show origin/master:scripts/commit_gate.py` 用基线脚本判定，而不是用 PR 里的脚本。两个易被忽略的配套细节：**评审必须绑定 commit**（评审期间有人 push，这次评审结果就没意义了；门禁报告必须带 commit sha，sha 变了就作废）；**便宜检查先跑**（顺序 lint → 单测 → 最小回归 → E2E 冒烟 → CI，倒过来就是在用最贵资源做最便宜的检查）。

### 4.4 新门禁先开观察模式：off / observe / enforce

- **off**：只记录、不介入，用来验证「门禁本身能跑通」。
- **observe**：记录「本来会被拦下」的提交，不真拦，用来评估误报率，确保没人被误伤。
- **enforce**：真拦。允许 commit message 里写理由豁免（`VERIFY-SKIP: <理由>`）；同一会话被拦两次后放行一次，避免 agent 卡死。

两个设计要点：**豁免必须带理由**（空白豁免等于没有门禁）；**observe 期日志要按周看**，若「本该拦截」里超过三成是误判，说明 trigger 写错了，先修 trigger 再切 enforce。

剩下三条短但都踩过的做法：**3 轮止损**（Claude 跑检查并修复，3 轮后仍失败就停下交人；没有轮次上限，AI 会在同一处反复改、越改越乱，还会顺手改断言）；**owner 自己写检查**（一直改到「能拦下 owner 自己会拦的东西」，拉人时要自己说明为什么，别让人从 diff 里猜）；**一个 reviewer 多轮推进**（不靠叠加更多 reviewer，而是调好主 reviewer，用 `REVIEW.md` 说明这次看什么，每轮承接上一轮结论与历史失败，而不是从零重查——「发现问题就再加一个脚本」通常只是多一份要维护的判据）。

## 五、验证器自己也要被验证

这是原文最「不像 AI 文章」的一节：他们定期评审评审者（review the reviewers）。对测试工程师而言，等价于「我凭什么相信我的测试资产是有效的」。

| 追踪指标 | 它在测什么 | 可落地口径 |
|---|---|---|
| **已合并改动的回滚率** | 通过验证却仍有问题的比例——漏报的硬证据 | AI 生成的用例合并后被 revert / 注释 / skip 的比例 |
| **合并前被 maintainer 驳回的比例** | 误报与噪音——判据太松或太吵 | AI 用例进审核后被人工驳回的比例 |
| **规模匹配的对照组**：一批「一直干净」的改动 | 防止只往「多报」方向调 | 抽一批没出过问题的改动，看门禁是否也在报——这才是误报率的真分母 |

没有对照组的门禁，只能证明它跑了，不能证明它有效。**分段 recall** 则暴露另一类损失：分别评估三个阶段——原始发现（raw findings）、验证之后（post-verification）、最终评审（final review）。理由是能看出系统是否在**丢失它本来已经发现的 bug**；任何把这些阶段合成一个端到端分数的评估，都看不出这个差别。判读口径示例：`lost_in_verify > 0.15`（去误报规则太激进，先放行「不确定」）／`lost_in_gate > 0.10`（trigger 漏了条件）／`recall_raw < 0.6`（判据本身不行，换测试类型）。

**三档重要性**：Important（阻断，必须修）／ Nit（记录，不阻断，进技术债清单）／ **Pre-existing**（之前就有、不该由作者负责——记录并归因到存量问题，不阻断本次）。Pre-existing 这一档解决的是「把历史遗留算到本次改动头上，作者不服」的争议，也是让门禁不被绕过的关键。**调到「过拟合之前」就停手**：把召回率往上调到「下一个改进只是在迎合评估集、而不是真的在抓 bug」的那个点，就停——评估的目的是决定要不要停手，不是把分数做高。

## 六、把 miss 变成 rule

原文的机制与「错题集 + 出题」同构，差别在于它被做成了一条**带准入条件的流水线**：

| 路径 | 准入条件 | 防什么 |
|---|---|---|
| ① 从人工评审意见与 PR 回滚中提炼模式 | ① 必须在 ≥2 个 PR 出现 ② 必须能从 diff 识别 ③ 由三个 agent 尝试反驳 ④ 人工在 PR 里复核批准 | 把一次偶发误判写成永久规则；把「抽象到 diff 看不出来」的教训写成规则（等于没写） |
| ② 用已知故障回放 | 拿关联已知故障的 PR 让三个 bug finder 各跑：≥2 个找到 = 可检测 bug；在小 diff 上被漏掉 = 值得写进 `REVIEW.md` 的缺口 | 凭感觉补规则；补完不知道有没有用 |

对应三个动作：**反向证伪**（每条新规则先被三个角度反驳，反驳不掉才入池）、**diff 可识别性**（写不出一句「看到什么代码特征就查它」，说明它无法在工作里复用）、**回放验证**（抽 20 条历史真实问题做回放集，是判断「用例能不能抓到真问题」最便宜的办法）。

**flaky 的处理纪律（近乎逐字）**：「Claude 不能跳过它们、不能加 sleep、不能重试到通过。如果它找不到根因，就删掉这条测试，并写下为什么。」

| 场景 | 错误做法 | 纪律下的正确做法 |
|---|---|---|
| UI 元素偶发定位失败 | `time.sleep(3)` / 超时调到 30s | 改显式等待条件（visibility_of_element_located）；仍不稳则判定「判据不适配此页面」，改用 rubric 的 DOM 断言 |
| 接口偶发断言失败（金额） | `--reruns 2` | 判定为浮点比较错误，改 Decimal / approx；不允许重试 |
| 环境偶发 502 | 重试到通过 | 归为环境问题：健康检查前置，环境不健康就不跑业务用例 |

**规则要清理**：「测试套件、验证步骤和 .md 文件，只要你不管它就会一直长。」清理不是删知识，是把「不再触发」的规则降频，让每条留在高频位置的规则都值得被跑。

## 七、90 天落地：三个转变、三阶段、五件 P0

三个转变（这是「怎么更好做自动化测试」的正面回答）：

| 维度 | 转变前 | 转变后 | 成功的标志 |
|---|---|---|---|
| **产出物** | 追求用例数量（1217 / 842 / 674） | 追求判据强度：每类失败模式由哪种判据兜住 | 能说出「这类 bug 我靠哪一层拦」，而不是「我有多少条用例」 |
| **角色** | 我写测试，人读报告 | 我设计验证器 + 审证据，AI 写执行层 | 时间从「读 diff / 看报告」转向「改 rubric / 看误报率」 |
| **准入** | 跑通就合并，重测试交给 Jenkins | 提交自带验证戳，便宜检查前置 | 每个 commit 都能回答「它是怎么被验证的」，包括回答「none」 |

| 阶段 | 交付物（必须落盘） | 验收门禁（0/1 判据） |
|---|---|---|
| 第 1 月：验证变资产 | verify skill（含硬规则）+ trigger 清单 + 3 轮止损 + 门禁 observe 日志 | 每次出题/批改能说出命中哪几条 trigger；observe 日志「本该拦截」占比 < 30% |
| 第 2 月：判据换抗糊弄的 | 金额/幂等/往返三个性质测试 + 一个差分测试 + 覆盖率门禁切 enforce | 性质测试在 CI 稳定通过（无 flaky）；差分测试能跑出 ≥1 个真实差异或被清单合理解释 |
| 第 3 月：验证器可度量 | 分段 recall 脚本 + 20 条历史问题回放集 + revert/驳回率台账 + 规则清理三条 | 能报出 raw / post / final 三个数；回放集命中率 ≥ 60%；至少 1 条规则被降频 |

**五件 P0（按性价比）**：① 写 verify skill（半天，唯一「写完立刻每天受益」的事）；② 错题清单加 trigger 两列（1 小时，只改 markdown，把「到期抽题」变成「按需命中」）；③ 浮点金额的性质测试（2 小时，同时治浮点断言与「手写代码缺 return」）；④ 受保护路径 + 门禁读基线（半天，把审核原则变成权限机制）；⑤ 提交门禁 observe 模式（1 小时，先攒两周误报数据）。**四件「看起来有用、实际会害我」的事**：一上来就 enforce（误拦两次后所有人开始找绕过办法）；用性质测试替代业务用例（反例不等于业务语义）；把生成用例数当成果（674 条若一半抓不到真问题，比 438 条更糟）；加更多脚本 = 更好验证（多一个脚本通常只是多一份要维护的判据）。

## 八、面试转化：三个追问

**Q1「AI 生成的用例，你怎么保证可信？」** 三层答法：**判据层**——不只看「能跑通」，看能不能抓到真 bug，用历史真实问题做回放集；**机制层**——改动不能修改判定它的检查，断言、conftest、门禁脚本设为受保护路径，AI 只有用例文件写权限；**度量层**——revert 率 / 人工驳回率 / 对照组误报率。30 秒版：「我不靠『用例能跑通』保证可信，那是最容易被糊弄的判据。我用三层：判据要难以糊弄、机制上让 AI 改不了判据、验证器本身要被度量。」

**Q2「覆盖率门禁怎么落地，不变形式主义？」** 四步：**先定口径**（增量优先于全量，且区分「行覆盖」与「断言覆盖」）；**再定灰度**（off → observe → enforce，观察期复核误报）；**防凑数**（新增用例必须能杀掉一个变异或复现一个真实问题，否则不计入）；**定归因**（打 Pre-existing 标签，存量问题不阻断但进技术债，否则作者永远在替历史还债）。

**Q3「AI 写的测试，谁来测它？」** 这题几乎就是在问第 05 章。答法：低成本 oracle = 历史真实问题回放（≥2/3 抓到才认为有效，对应原文「三个 finder ≥2 命中」）；对照组 = 没有问题的改动（防把「多报」当「更强」）；分段看召回（原始 → 去误报 → 最终拦截，只看一个数会把「验证环节自己丢掉的 bug」藏起来）。

**风险表述**：不要说「我用 AI 生成了 674 条用例，效率提升 50%」（只有数量没有有效性）、「语法检查通过就能入库」、「覆盖率从 30% 提到 90%」而不说口径、「遇到 flaky 就加重试」。要说「我把 AI 的产出接进一套它改不动的判据里，再用历史真问题回放验证判据本身」、「判据分三类：E2E 保证能用、性质测试覆盖想不到的边缘、差分测试接住迁移」、「门禁先 observe，先算误报率再谈强制」、「每条踩过的坑都会变成一条可由 diff 触发的检查项」。

## 九、七条原则速查

| # | 原则 | 一句话判据 |
|---|---|---|
| 1 | 判据要难以糊弄 | 如果一条检查「重试就能过」，它就不是检查 |
| 2 | 检查不能被被测者修改 | 判定者与受判者必须在不同权限域里 |
| 3 | 先便宜后贵 | lint → 单测 → 最小回归 → E2E → CI，顺序不可倒 |
| 4 | checklist 按 diff 触发 | 每条规则必须写得出「看到什么代码特征就查它」 |
| 5 | 新门禁先 observe | 先算误报率再谈强制；误拦两次就会有人开始绕过 |
| 6 | 验证器自己要被度量 | 回滚率 / 驳回率 / 对照组误报率 + 分段 recall |
| 7 | 失误变规则，规则要清理 | ≥2 次复现 + 可 diff 识别 + 可被反驳才入池；不触发的降频 |

> 测试工作的重心，从「我写了多少条用例」搬到「我设计的判据有多难被糊弄、以及这套判据本身有没有被验证过」。前者是体力，后者才是那个岗位要的东西。

## 🔗 关联文档

- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code 学习笔记]] —— 工具能力与工作流的基础盘
- [[wiki/语雀/claude-code/Harness Engineering（驾驭工程）|Harness Engineering（驾驭工程）]] —— 约束与验证如何构成 agent 的运行骨架
- [[wiki/语雀/claude-code/常用SKILL总结|常用 SKILL 总结]] —— verify skill 的同类组织方式
- [[wiki/软件测试学习资料/15_AI接口自动化SKILL系统学习资料|15_AI 接口自动化 SKILL]] —— 接口自动化侧的门禁与用例生成
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI 编码 Agent 五工具对比]] —— 各工具在验证环节的差异
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI 产品测试进阶路线（进阶版）]] —— 面试考点的体系化补充

## 📎 源文件

`.raw/AI相关学习资料/验证才是产能-ClaudeCode验证体系精读与落地.html`

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI产品测试进阶路线与面试考点-进阶版]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点|AI产品测试进阶路线与面试考点]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/AI编码Agent五工具对比分析报告|AI编码Agent五工具对比分析报告]] — 同目录知识群
- [[wiki/软件测试学习资料/15_AI接口自动化SKILL系统学习资料|15_AI接口自动化SKILL系统学习资料]] — Claude Code主题关联
- [[wiki/语雀/claude-code/Claude Code学习笔记|Claude Code学习笔记]] — Claude Code主题关联
- [[wiki/语雀/claude-code/常用SKILL总结|常用SKILL总结]] — Claude Code主题关联
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare-security-audit-skill项目解析与学习报告]] — 标签关联：面试考点
<!-- AUTO-LINK-INDEX:END -->
