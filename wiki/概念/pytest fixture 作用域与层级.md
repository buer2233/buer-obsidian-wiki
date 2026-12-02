---
type: concept
title: "pytest fixture 作用域与层级"
created: 2026-12-02
updated: 2026-12-02
tags:
  - 概念
  - pytest
  - 测试框架
  - 面试考点
status: seed
related:
  - "[[wiki/软件测试学习资料/03_Python测试开发框架设计学习资料|Python 测试开发框架设计]]"
  - "[[wiki/软件测试学习资料/02_pytest必背学习资料|pytest 必背]]"
  - "[[wiki/软件测试学习资料/05_接口自动化必背学习资料|接口自动化必背]]"
sources:
  - ".raw/软件测试学习资料/03_Python测试开发框架设计学习资料.md"
  - ".raw/软件测试学习资料/02_pytest必背学习资料.md"
---

# pytest fixture 作用域与层级

**一句话结论：fixture 的作用域决定「这份资源被创建几次、何时销毁」——`function` 隔离用例、`class`/`module` 按容器复用、`session` 管理全局资源；作用域选错的典型症状是「用例互相污染」或「重复登录拖慢整个套件」。**

## 定义

| scope | 生命周期 | 典型用途 |
|---|---|---|
| `function`（默认） | 每条用例一次，用完销毁 | 需要隔离的测试数据、临时文件、mock |
| `class` | 每个测试类一次 | 同类用例共享的前置状态 |
| `module` | 每个 `.py` 文件一次 | 模块级共享资源（如一次性建好的数据集） |
| `package` / `session` | 整包 / 整个会话一次 | 登录态、数据库连接池、浏览器实例、全局配置 |
| `dynamic`（`fixture(scope=...)` 运行时决定） | 由 `request.scope` 决定 | 插件里复用同一 fixture 定义 |

## 原理

### 注入层级与可见性

```
conftest.py（项目根）      ← 全库可见
  └── conftest.py（子目录） ← 该目录及子目录可见
        └── 测试文件内定义   ← 仅本文件可见
```

- pytest **自动发现** `conftest.py`，无需 import；同一个 fixture 名在更近的层级定义会**覆盖**上层（就近优先）。
- `autouse=True` 让 fixture 自动注入，不需要用例显式声明——适合公共上下文（日志、环境标记、失败截图），但**不该用 autouse 做有副作用的重资源初始化**，否则排查成本极高。

### 作用域决定「创建次数」

| 组合 | 效果 |
|---|---|
| `session` 建连接 + `function` 清数据 | 常见组合：连接复用、数据隔离 |
| 两个 fixture 依赖不同 scope | **宽作用域不能依赖窄作用域**（`session` fixture 里不能用 `function` fixture），否则报 `ScopeMismatch` |
| `function` 里做登录 | 用例数一多直接拖垮总时长 |

### yield 与清理

```python
@pytest.fixture(scope="session")
def api_client():
    client = ApiClient()          # setup
    yield client                  # 交给用例
    client.close()                # teardown，无论用例成败都会执行
```

`yield` 之后的代码就是 teardown；要判断「用例失败时也要清理」，`yield` 写法天然满足，比 `addfinalizer` 更直观。

## 常见误区

1. **一律用 `function` 作用域**——最安全但最慢：几百条用例各登录一次，套件时长会成倍膨胀。正确做法是**分层**：全局资源 session、隔离数据 function。
2. **`session` fixture 里改全局状态**——宽作用域的副作用会渗透到后续所有用例，且失败现场难定位。
3. **宽依赖窄**——`session` fixture 里引用 `function` fixture 会直接 `ScopeMismatch`；反之（窄依赖宽）是合法的。
4. **把 teardown 写在 `return` 之后**——`return` 会终止函数，teardown 不执行；必须用 `yield`。
5. **以为 `autouse` 比显式声明更「高级」**——它降低了可读性与可控性，只适合真正全局的横切能力（日志、标记、清理）。

## 分层设计建议（面试可展开）

| 层 | 放什么 | 理由 |
|---|---|---|
| 项目根 `conftest.py` | 环境配置、会话级客户端、报告钩子 | 全局只初始化一次 |
| 业务目录 `conftest.py` | 该模块的测试数据工厂、鉴权封装 | 就近可见、避免全局污染 |
| 用例文件 | 仅本用例需要的临时资源 | 隔离性最强 |

配套钩子：`pytest_runtest_makereport`（拿到失败阶段与异常）、`pytest_collection_modifyitems`（用例筛选/排序）、`pytest_sessionstart` / `pytest_sessionfinish`（全局起止）。

## 在本库中的位置

- 框架分层的完整论述（配置层、用例层、数据层、报告层）：[[wiki/软件测试学习资料/03_Python测试开发框架设计学习资料|Python 测试开发框架设计]]
- fixture / hook 的面试速记：[[wiki/软件测试学习资料/02_pytest必背学习资料|pytest 必背]]
- 在接口自动化里的实际用法：[[wiki/软件测试学习资料/05_接口自动化必背学习资料|接口自动化必背]]

## 关联

- [[wiki/软件测试学习资料/03_Python测试开发框架设计学习资料|Python 测试开发框架设计]] — 分层架构的原始出处
- [[wiki/软件测试学习资料/02_pytest必背学习资料|pytest 必背]] — 面试口径
- [[wiki/软件测试学习资料/05_接口自动化必背学习资料|接口自动化必背]] — 登录态与数据准备的实际写法

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/软件测试学习资料/02_pytest必背学习资料|02_pytest必背学习资料]] — 接口自动化主题关联
- [[wiki/软件测试学习资料/03_Python测试开发框架设计学习资料|03_Python测试开发框架设计学习资料]] — 接口自动化主题关联
- [[wiki/软件测试学习资料/05_接口自动化必背学习资料|05_接口自动化必背学习资料]] — 接口自动化主题关联
- [[wiki/概念/Top-k与Top-p采样|Top-k与Top-p采样]] — 标签关联：面试考点
- [[wiki/概念/提示词工程与上下文工程|提示词工程与上下文工程]] — 标签关联：面试考点
- [[wiki/概念/提示词注入|提示词注入]] — 标签关联：面试考点
- [[wiki/概念/LLM-as-a-Judge|LLM-as-a-Judge]] — 同目录知识群
- [[wiki/概念/LLM评测|LLM评测]] — 同目录知识群
<!-- AUTO-LINK-INDEX:END -->
