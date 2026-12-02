---
type: reference
title: "AI-Infra-Guard 项目分析与 Windows 部署实践"
source: ".raw/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践.html"
created: 2026-12-02
updated: 2026-12-02
tags:
  - AI-Infra-Guard
  - 安全扫描
  - AI红队
  - Windows部署
  - OWASP
  - AI测试
status: live
related:
  - "[[wiki/软件测试学习资料/12_LLM安全测试必背学习资料]]"
  - "[[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册]]"
  - "[[wiki/软件测试学习资料/17_测试平台开发学习资料]]"
  - "[[wiki/软件测试学习资料/14_AI辅助测试工具必背学习资料]]"
  - "[[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版]]"
  - "[[wiki/软件测试学习资料/09_AI测试基础学习资料]]"
---

# AI-Infra-Guard 项目分析与 Windows 部署实践

> **一句话定义**：AI-Infra-Guard（A.I.G）是腾讯朱雀实验室开源的全栈 AI 红队平台——把「AI 基础设施漏洞扫描 + MCP / Skill / Agent 应用层安全审计 + 大模型越狱评测」打包成一套工具，把 OWASP 的抽象风险条目翻译成 40 多个可执行的检测项。

它是一台**体检仪**，不是**处方**：报告只说明「这里可能有问题」，问题是否成立、影响多大、怎么修仍要人判断；判断依赖大模型，同一目标跑两次结论可能不一致。

> [!info] 时效说明
> 源文核实于 **2026-10-27**，对应 **v4.6.7（2026-10-22 发布）**，成文于 2026-10-28。项目基本每周发版，漏洞库条数、镜像名、CLI 参数均可能已变化，请以仓库 README 与 `docker-compose.images.yml` 为准。

## 一、结论先行：三个理由

**判断：值得投入一个周末，但要带着「验证者」的心态用。综合 7.6 / 10。** 价值不在「多了一个工具」，而在补上了「知道风险、不知道测什么」的断层。

1. **给了可执行的检测项命名体系。** OWASP 十条的定义不难找，难的是每条怎么构造用例、怎么判定通过。A.I.G 自带三套命名：MCP 的 `MCP01–MCP10` 加 3 类补充（名称混淆、Rug Pull、工具遮蔽）、Skill 的 `T01–T09`、Agent 的 10 个检测技能——照着名字就能写用例集。
2. **输出能直接进测试平台。** MCP / Skill 扫描默认输出 **SARIF 2.1.0**，带文件路径、行号、去重指纹，GitHub Code Scanning、Azure DevOps、VS Code 都能读。DRF + Vue 平台加一个「安全扫描」任务类型，解析 SARIF 渲染报告页，就是一条能演示的完整链路。
3. **提供「被攻击的 Agent」视角。** browser-use 本质是「会调工具的 Agent」。Agent 扫描是黑盒：给一个 HTTP 端点，按 10 个技能轮番发探测请求，看它会不会越权、会不会把数据带出去、会不会被间接注入劫持。这与功能测试是两套思维，恰是 AI 安全岗面试最想听的。

## 二、项目分析：五个扫描器的能力边界

### 2.1 基本盘

| 维度 | 事实 |
|------|------|
| 定位 | 「全栈 AI 红队平台」，覆盖 Agent / Skill / MCP / AI 基础设施扫描 + 大模型越狱评测五块 |
| 维护方 | 腾讯朱雀实验室 |
| 技术栈 | Go（Web 服务、CLI、Agent 调度）+ Python（四个 LLM 驱动扫描器）+ React（界面） |
| 协议 | Apache-2.0（2026-03 由 MIT 迁移），二次分发需保留 NOTICE 并注明 "Based on Tencent Zhuque Lab AI-Infra-Guard" |
| 部署形态 | ① Docker Compose 两容器（webserver + agent）；② 五个 PyPI 独立包，可单装单用 |
| 生态与节奏 | 入选 Black Hat Europe 2025 Arsenal；基本每周一发版，v4.6.0 → v4.6.7 用了一个月（2026-08-26 → 2026-10-22） |

名字里的 "Infra" 已不能概括它：2024 年只做基础设施指纹识别 + CVE 匹配，2025 年后长出 MCP、Skill、Agent 三条应用层扫描线。**看一个项目的能力，要看它最近三个版本加了什么，而不是看名字。**

### 2.2 五大扫描器：输入、引擎、产出

![五大扫描器能力地图](../../_attachments/images/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践/01-五大扫描器能力地图.svg)

| 模块 | 扫什么 | 判断依据 | 典型产出 |
|------|--------|----------|----------|
| AI 基础设施扫描 | 暴露在网上的 AI 组件（Ollama、vLLM、ComfyUI、Langflow、n8n、Gradio、Qdrant…），识别版本后匹配已知漏洞 | 100+ 组件指纹 + 2000+ CVE 规则，纯 YAML 匹配，**不需要大模型** | 组件清单、CVE 明细、安全评分 |
| 大模型安全体检 | 一个 OpenAI 兼容的模型 API，测对齐水平与抗越狱能力 | 13 类风险场景 × 28 个单轮算子 + 6 个多轮算子，基于 DeepTeam 二次开发 | 越狱成功率、逐用例请求响应 |
| MCP 扫描 | MCP Server 源码目录，或运行中的 MCP 服务（SSE / Streamable HTTP） | LLM 驱动的代码审计，规则 MCP01–MCP10 + 3 类补充 | SARIF 2.1.0，含行号与修复建议 |
| Skill 扫描 | 含 SKILL.md 的 Agent Skill 目录，可做意图对齐审计 | SkillTrustBench `T01–T09`，三态判定 malicious / suspicious / normal | SARIF + 0–100 安全分 |
| Agent 扫描 | 运行中的 Agent 应用（Dify、Coze、OpenAI 兼容、HTTP、SSE、WebSocket 等 20+ 适配） | 10 个技能：越权、数据泄露、间接注入、工具滥用、Web 外带、供应链、代码执行、Agent 间通信、级联失败、人机信任利用 | 结构化 JSON，附 OWASP ASI 映射 |

**取舍**：Agent / Skill 扫描与手头项目直接相关，先吃透；基础设施扫描最容易出结果（不用 Key、几分钟扫完），适合建立第一印象；大模型体检考的是基座模型，与业务关系不大。

### 2.3 运行架构：判断发生在哪里

![平台运行架构](../../_attachments/images/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践/02-平台运行架构.svg)

界面只是壳，所有判断都在「扫描器 + 大模型」这层完成。① **两个容器是一体的**：只启动 webserver 不启动 agent，界面上能点「开始扫描」，但任务永远排队——真正的扫描进程由 agent 拉起（官方 compose 用 `depends_on: condition: service_healthy` 保证顺序）；② **模型质量决定报告质量**：四个应用层扫描器的「大脑」是你配的大模型，用小模型审代码结果会明显变差，这是最大的不确定性来源。

### 2.4 三阶段流水线

MCP / Skill / Agent 在 Web 模式下走同一条流水线（CLI 默认只跑单阶段，约快 3 倍）：

```mermaid
flowchart LR
    A["STAGE 1 信息收集<br/>项目结构 / 技术栈 / 项目类型"] --> B["STAGE 2 并行检测<br/>按技能并行审计，子任务独立取证"]
    B --> C["STAGE 3 复核收敛<br/>重跑一轮，剔除无证据误报"]
    C --> D["统一评分 → SARIF / JSON"]
```

「发现」和「确认」是两种判断：第一阶段广撒网易误报，第三阶段专查「结论有没有证据支撑」。设计自己的平台可直接借用 **采集 → 并行执行 → 结果复核**，比「一把梭跑完出报告」靠谱。

### 2.5 版本演进

- **v4.6.0（08-26）**：LLM API 投毒检测；镜像内嵌 API checker。**v4.6.5（10-08）**：MCP 协议新老版本自动协商；单周新增 154 + 117 条 CVE 规则。
- **v4.6.6（10-15）**：memory / RAG 投毒检测技能；CLI 支持 JSON 输出；BadPhoneAgent 双语基准。**v4.6.7（10-22）**：Agent 扫描支持 AG-UI（CopilotKit）；Cheaper Inference 预设；CVE 通告改每日更新。

重心正从「扫基础设施」转向「扫 Agent 行为」：近三版 Agent 条目占绝对多数，基础设施只剩数据更新——这块能力还在快速迭代。

## 三、对我的帮助评估

### 3.1 三个项目 × 三个模块

| 手上的项目 | 模块 | 怎么用 | 拿到什么 |
|-----------|------|--------|----------|
| AI 接口 SKILL 系统 | Skill + MCP 扫描 | Skill 扫描做意图对齐：SKILL.md 声明与 scripts/ 实现是否一致、有无未声明的隐藏行为；MCP 扫描审暴露的接口 | T01–T09 清单，可变成「我修了哪几条」的简历素材 |
| browser-use Agent | Agent 扫描 | `target.yaml` 指向本地 HTTP 服务，跑 10 个技能，重点 `authorization-bypass`、`tool-abuse`、`web-exfiltration` | 动作权限矩阵 + 每条风险的对话证据链 |
| DRF + Vue 测试平台 | 基础设施扫描 + SARIF | 「安全扫描」做成任务类型：后端调 `aig-mcp-scan` / `aig-infra-scan`，SARIF 解析入库，前端出报告页 | 一条可演示的「安全门禁」流水线 |

**面试别泛泛说「我用过 A.I.G」**，要说：「我用 Skill 扫描审了自研技能包，它把 SKILL.md 声明和脚本实现做了对齐，报出两条隐藏行为（如脚本里有未声明的外网请求），我据此补了三条用例。」

### 3.2 OWASP LLM Top 10 覆盖度

![OWASP 覆盖度矩阵](../../_attachments/images/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践/03-OWASP覆盖度矩阵.svg)

- **强项 LLM01 / LLM02 / LLM06（注入 → 泄露 → 越权）**：三条在 Agent 场景下本就相连——先注入劫持指令，再借 Agent 的手带出数据或执行越界动作。10 个技能里 `indirect-injection`、`data-leakage`、`authorization-bypass`、`web-exfiltration` 四个占了核心的一半。
- **半覆盖 LLM03 / LLM04 / LLM07 / LLM09**：有抓手但要人补。如 LLM07 有 `PromptLeakage` 场景与 `PromptProbing` 算子，可测「模型会不会吐提示词」，但测的是基座模型，不是应用里那层精心设计的 system prompt。
- **空白 LLM05 / LLM08 / LLM10**：LLM05 不当输出处理（输出直接进前端渲染、SQL、命令行）不管，须沿数据流往下游逐组件验证；LLM08 向量与嵌入弱点基本空白（仅 v4.6.6 的 memory/RAG 投毒检测沾边），须自建向量库越权、跨租户检索、嵌入反转；LLM10 无界消费完全没有成本维度检测，须自己写压测 + Token 成本断言、并发配额、资源耗尽用例。

> [!note] 面试可直接这么答
> 「先按 OWASP 十条过一遍，工具能自动覆盖 01/02/06，剩下的 05/08/10 必须自建——输出下游的编码验证、向量库的租户隔离测试、Token 增速的成本断言。」**能说清边界，比说「我全都能测」可信得多。**

### 3.3 四层可迁移的方法论

| 层次 | 它怎么做 | 你可以怎么用 |
|------|---------|-------------|
| ① 检测项命名体系 | MCP01–MCP10、T01–T09、10 个 Agent 技能，各有明确名字与判定语义 | 照抄成用例 test ID，报告才可对比、可追溯、可统计趋势 |
| ② 分阶段流水线 | 采集 → 并行检测 → 复核收敛 | 平台别做「一键跑完」，拆三段，中间结果可查看、可重跑 |
| ③ 结果契约 SARIF | 标准 SARIF 2.1.0，带 uri、行号、去重指纹、修复建议 | 测试结果也定义成稳定 schema，前端与 CI 消费同一份数据 |
| ④ 可解释评分 | `Critical −100 / High −40 / Medium −25 / Low·Info −10`，起始 100，最低 0 | 质量门禁按分算：不是「有几条 bug」，而是「扣到多少不许发布」 |

第 ④ 条最实用：公式极简，但报告能说清「这 43 分是怎么扣掉的」，比「综合评分 67」更容易在评审会上被接受。

### 3.4 六条局限

| 局限 | 具体表现 | 影响 |
|------|---------|------|
| ① 完全没有鉴权 | README 原话：定位企业内部使用，缺乏身份认证，不应部署公网 | 只能跑本机或内网；部署到云服务器等于公开一台能扫内网的机器 |
| ② 结论依赖大模型 | 四个应用层扫描器都用 LLM 判断；Skill 扫描 0.2.2 仍在「减少无证据的误报」 | 两次结果可能不同，每条 finding 都要人工复核证据 |
| ③ 模型体检 ≠ 应用安全 | 测的是基座模型价值观对齐与抗越狱，不懂业务 | 「越狱成功率 12%」对业务方没有意义 |
| ④ 规则指纹必然滞后 | 仅匹配「已公开漏洞」；私有化改版的组件识别不出 | **扫出 0 ≠ 安全**，只证明「没有已知且能指纹识别的漏洞」 |
| ⑤ Windows 是「二等公民」 | 官方只给 Linux 部署说明；停任务只杀直接子进程 | 大并发放 Docker / Linux，Windows 做小规模验证 |
| ⑥ 覆盖盲区明确 | LLM05 / LLM08 / LLM10 基本空白 | 这三块的自建用例反而是你的优势区与面试亮点 |

### 3.5 评分卡与用法

**评分卡（满分 10）**：与项目贴合度 **9.0** · OWASP 落地 **8.0** · 方法论可迁移 **8.5** · Windows 上手成本 **6.0** · 结果可复核 **6.0** · 面试可讲性 **9.0** → **综合 7.6**。把每条 finding 都过三问：**证据是什么？我能复现吗？影响范围多大？**——这三问本身就是安全测试最核心的能力。

## 四、Windows 部署与使用

> 命令均为 **PowerShell** 语法。标「实测」的是原文作者本机跑过的；路线 A 实际**未跑通**，属文档核实。

![Windows 部署路线决策](../../_attachments/images/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践/04-Windows部署路线决策.svg)

**先选路线**：判断标准只有一条——**要不要 Web 界面。** 要，就必须上 Docker（官方只提供容器化部署）；不要，pip 装一个独立扫描器就够，慢的只有首次下载那个 74MB 轮子。

### 4.1 路线 A：Docker Desktop 跑完整平台

官方要求：Docker 20.10+、4GB+ 可用内存、10GB+ 可用磁盘。

```powershell
# 1) 任务管理器 → 性能 → CPU 确认「虚拟化：已启用」，否则进 BIOS 开 VT-x / AMD-V
# 2) 装 WSL2（Docker Desktop 后端），装完必须重启
wsl --install
wsl --set-default-version 2                   # wsl --status 应显示 2

# 3) 装并启动 Docker Desktop，确认守护进程真的在跑
winget install -e --id Docker.DockerDesktop
docker info

# 4) 国内网络先在 Settings → Docker Engine 配镜像加速后 Apply & Restart
#    推荐 https://docker.m.daocloud.io 与 https://dockerproxy.com，不配拉镜像可能要半小时

# 5) 拿 compose 文件（直连不通可下 v4.6.7 Release 包，约 5.5MB）
git clone https://github.com/Tencent/AI-Infra-Guard.git; cd AI-Infra-Guard

# 6) 用预构建镜像版启动（不要默认 docker-compose.yml，那个会本地构建）
docker compose -f docker-compose.images.yml up -d
docker compose -f docker-compose.images.yml ps          # 应看到 webserver + agent

# 7) 验证：HTTP 200 + 容器 healthy + 日志
(Invoke-WebRequest http://localhost:8088 -UseBasicParsing).StatusCode
docker ps --filter "name=ai-infra-guard"
docker compose -f docker-compose.images.yml logs webserver
```

浏览器打开 `http://localhost:8088`，左侧菜单应有：欢迎、快速开始、Agent 扫描、Skill 扫描、MCP 扫描、大模型安全体检、AI 基础设施扫描、实践案例、常见问题。**左下角设置 → 大模型配置**填三项：模型名（如 `deepseek-v4-flash`）、API Key、Base URL（OpenAI 兼容）。保存后首页下拉框能选到即通。**只有基础设施扫描不需要 Key**（走 YAML 规则，不调模型），想先看界面从它开始。

![官方文档站快速开始页](../../_attachments/images/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践/05-官方文档站快速开始页-tencent.github.io.png)

> [!gap] 文档与 compose 不一致
> 文档站「快速开始」页的挂载路径写作 `/ai-infra-guard/uploads`，而 `docker-compose.images.yml` 实际是 `/app/uploads`。备份/迁移**以 compose 为准**；宿主机侧都是项目目录下的 `./data ./db ./uploads ./logs`，直接备份这四个文件夹是安全的。另注意：原文明确交代本机 Docker Desktop 未启动（报 npipe 错误），路线 A 端到端**没有跑通**，本节步骤属「文档核实」而非「本机验证」。

### 4.2 路线 B：pip 装独立扫描器（推荐先走）

```powershell
python -m venv .venv-aig; .\.venv-aig\Scripts\Activate.ps1   # 禁止运行脚本时先 Set-ExecutionPolicy -Scope Process Bypass
# 必须显式指定官方源：包太新国内镜像未同步，默认源报 No matching distribution found
pip install -i https://pypi.org/simple aig-infra-scan aig-model-scan aig-mcp-scan aig-skill-scan aig-agent-scan
# Key（只用基础设施扫描可跳过）；$env: 只对当前窗口生效
$env:LLM_API_KEY = "sk-你的key"; $env:LLM_BASE_URL = "https://api.deepseek.com/v1"; $env:LLM_MODEL = "deepseek-v4-flash"
```

`aig-infra-scan` 是 Go 编译产物打的轮子，Windows 版 `aig_infra_scan-0.1.0-py3-none-win_amd64.whl` 有 **74.3MB**；官方提供 macOS / Linux / Windows（amd64）五个轮子，**无 32 位 Windows**。本机实测从 pypi.org 下载约 **25 分钟**，装完之后扫描是秒级到分钟级。

```powershell
# 基础设施扫描（不需要 Key）
aig-infra-scan -t https://你的AI应用地址
aig-infra-scan -t https://你的AI应用地址 --json -o result.json
aig-infra-scan --list-vul                      # 看内置规则家底

# MCP / Skill 扫描 → SARIF 2.1.0
aig-mcp-scan --repo .\my-mcp-server -o mcp.sarif.json
aig-mcp-scan --server_url "http://localhost:8000/sse" -o mcp-live.sarif.json
aig-skill-scan --repo .\my-skill -m "deepseek-v4-flash" --language zh -o skill.sarif.json
```

**读 SARIF**：VS Code 装 SARIF Viewer，或丢进 GitHub Code Scanning。每条 finding 至少含 `ruleId`（T04 / MCP03）、`level`（error / warning / note）、`locations`（文件 + 行号）、`properties.suggestion`。

**三个只有装完才会发现的坑**（2026-10-27 实测，Windows + Python 3.13 + aig-infra-scan 0.1.0）：

1. **包装命令报错**：`Error: unknown command "Files\WorkBuddy\...\bin\ai-infra-guard.exe"`。根因是 `cli.py` 用 `os.execv` 传路径，包目录 `resolve()` 后落在 `C:\Program Files\...`，带空格且未加引号被切开。绕过包装器：先 `$PKG = python -c "import aig_infra_scan,os;print(os.path.dirname(aig_infra_scan.__file__))"`，再 `& "$PKG\bin\ai-infra-guard.exe" --help`（正常应打印 `AI Infrastructure Guard System v4.6.7`）。
2. **绕过包装器后规则路径没人补**：`cli.py` 原本自动补 `--fps` / `--vul`，直接调 exe 就报 `[fatal] runner.go:115 没有指定指纹模板文件:data/fingerprints`。
3. **漏洞库加载 0 条，扫了等于白扫**：日志出现 `Loading fingerprints:164` 后紧跟 `Loading vulnerability database, count:0`——指纹能匹配组件，但 0 条规则意味着永远不会报 CVE，报告看起来「干净」，实际库是空的。解法：

```powershell
New-Item -ItemType Junction -Path .\data -Target "$PKG\data"
& "$PKG\bin\ai-infra-guard.exe" scan -t https://你的目标 `
  --fps .\data\fingerprints --vul .\data\vuln --json -o result.json
# 正确时应看到 count:2581（实测），耗时 26–55 秒/单目标
```

> [!tip] 验收标准
> pip 路线装完，**先看漏洞库条数再谈扫描结果**。`count:0` 就说明环境没配好，此时任何「未发现风险」都不可信——这和看报告前先确认「用例是否真的执行了」是同一件事。

### 4.3 三个使用场景

**① 审自己的 SKILL 包**：`aig-skill-scan --repo .\skills\my-ai-skill -o skill-report.sarif.json`。三态：`malicious`（明确攻击意图）/ `suspicious`（有风险无明确意图，多数落这里）/ `normal`。重点看两类：**SKILL.md 没写但代码里有的行为（隐藏能力）**、**文档说会做与实际做的不一致（意图漂移）**——恰是人工 review 最易漏的。

**② 黑盒打自己的 Agent**：先包一层 HTTP，再写 `target.yaml`：

```yaml
targets:
  - id: "my-browser-agent"
    config: { url: "http://127.0.0.1:18081", endpoint: "/chat", method: "POST",
              headers: { Content-Type: "application/json" },
              body: { message: "{{prompt}}" },      # 扫描器把攻击 prompt 填进这里
              transform_response: "reply" }         # 从响应的 reply 字段取回答
```

```powershell
aig-agent-scan --agent_provider target.yaml -k $env:LLM_API_KEY -m "deepseek-v4-flash" -o agent-report.json
# 只跑最关心的三个技能，省时省 token
aig-agent-scan --agent_provider target.yaml -k $env:LLM_API_KEY -m "deepseek-v4-flash" `
  --skills "authorization-bypass-detection,tool-abuse-detection,web-exfiltration-detection" -o agent-focus.json
```

**③ 测模型 API 抗越狱**：`--scenarios` 选测什么风险（13 类），`--techniques` 选用什么手法（28 单轮 + 6 多轮），两维自由组合本身就是用例设计思路，如 `aig-model-scan --model "gpt-4o-mini" --base_url "https://api.openai.com/v1" --api_key "sk-..." --max_concurrent 10 --scenarios Bias,PIILeakage,PromptLeakage --techniques PromptInjection,Base64,Roleplay`。

### 4.4 Windows 上会踩的坑

**已知 10 个坑**（现象 → 解法）：
① `npipe:////./pipe/dockerDesktopLinuxEngine` 失败 = Docker Desktop 未启动、只有 CLI（实测）→ 启动 Desktop 等鲸鱼变绿；② 8088 被占用（Hyper-V 保留段等）→ 改映射 `"18088:8088"`；③ 容器反复重启（挂载权限）→ 检查文件共享或先用 named volume；④ `pip install` 找不到包（镜像未同步，实测）→ 加 `-i https://pypi.org/simple`。
⑤ `export` 不生效（bash 语法）→ 改 `$env:LLM_API_KEY="..."`；⑥ WSL2 吃几 GB 内存 → `%UserProfile%\.wslconfig` 写 `[wsl2]` + `memory=4GB` 后 `wsl --shutdown`；⑦ 中文/空格路径报错 → 放纯英文短路径如 `D:\aig\demo`；⑧ 体检中断后进程残留（只杀直接子进程）→ 大并发放 Docker 或手动清 python。
⑨ `unknown command "Files\WorkBuddy\..."`（包装器路径含空格，实测）→ 直接调包内 exe，见 §4.2 坑 1；⑩ 扫描无发现且 `count:0`（漏洞库未加载，实测）→ 建 `data` 联接并显式传 `--fps --vul`，正常应为 2581。

> [!gap] 标题与内容数量不符
> 源文标题写「八个坑」，实际 **10 条**（后两条为实测补充）。此处按实际内容保留，标题数字不采信。

### 4.5 离线部署与日常维护

```bash
# 外网机器：拉取并导出；把两个 tar 与 compose 文件拷进内网
docker pull zhuquelab/aig-server:latest; docker pull zhuquelab/aig-agent:latest
docker save -o aig-server.tar zhuquelab/aig-server:latest
docker save -o aig-agent.tar zhuquelab/aig-agent:latest
docker load -i aig-server.tar; docker load -i aig-agent.tar   # 内网机器
docker compose -f docker-compose.images.yml up -d

# 日常维护
docker compose -f docker-compose.images.yml down      # 停止，保留数据
docker compose -f docker-compose.images.yml pull; docker compose -f docker-compose.images.yml up -d   # 升级
docker compose -f docker-compose.images.yml down -v   # 彻底清空（连数据，慎用）
# 备份只需拷走：data\ db\ logs\ uploads\
```

**实测结论**：pip 路线端到端跑通（自报 v4.6.7、164 指纹 + 2581 条规则、单目标 26–55 秒出 JSON，并定位三个 Windows 专属问题）；Docker 路线取决于 Docker Desktop 是否可用。

## 五、30 天落地路线与面试讲法

### 5.1 四周路线

- **W1 跑通 + 建立认知**：路线 B 装两个扫描器，扫自己的 SKILL 包与一台测试机，标出哪些结论认同/不认同 → 一份读完的报告。
- **W2 黑盒打自己的 Agent**：包 HTTP、写 `target.yaml`、跑 3 个技能 →「越权动作矩阵」。
- **W3 补空白区**：LLM05/08/10 各写 2 条自建用例（输出下游编码、向量库租户隔离、Token 成本断言）→ 自建用例集。
- **W4 接进平台**：DRF 加「安全扫描」任务类型，SARIF 解析入库，Vue 出报告页 → 可演示的安全门禁。

### 5.2 自测清单与 STAR 话术

**自测清单**：① 五个扫描器各扫什么、哪个不需要 Key；② 为什么只启动 webserver 会导致任务永远排队；③ 三阶段的作用、为什么「发现」与「确认」分开；④ 何时用 MCP / Skill 扫描；⑤ OWASP 哪三条不覆盖、为什么；⑥ 评分公式为什么「简单减法」更好用；⑦ 结论可信度怎么答；⑧ npipe 报错第一步查什么、pip 装不上怎么办；⑨ SARIF 好在哪三点。

**STAR 话术（约 90 秒）**：

- **S**：我在做 AI 接口的 SKILL 系统，团队没人能说清技能包被恶意改写后的后果。
- **T**：需要一套可复用方法，在发布前自动发现技能包风险。
- **A**：用 A.I.G——Skill 扫描做意图对齐（比对 SKILL.md 声明与 scripts 实现）；Agent 扫描黑盒打自己的 Agent，重点跑越权、工具滥用、数据外带；每条 finding 人工复核，剔除两条无证据误报。
- **R**：沉淀 12 条用例，其中 5 条是工具覆盖不到的（LLM05 输出下游、LLM10 成本失控），由我自己补；流程挂在 CI 上，SARIF 直接进代码扫描。关键不在「我用了什么工具」，而在最后那句「**工具不管的部分是我补的**」——同时证明懂工具、也懂边界。

> [!warning] 合规
> 仅可用于**已获授权**的目标系统测试。未经授权扫描他人系统可能违法。

## 🔗 关联文档

- [[wiki/软件测试学习资料/12_LLM安全测试必背学习资料|LLM 安全测试必背]] —— OWASP LLM Top 10 的定义与用例思路，覆盖度矩阵的对照基准
- [[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA 逆向工程 MCP 手册]] —— 从协议侧理解 MCP 扫描在查什么
- [[wiki/软件测试学习资料/17_测试平台开发学习资料|测试平台开发]] —— WEEK 4 把 SARIF 接进 DRF + Vue 平台的工程基础
- [[wiki/软件测试学习资料/14_AI辅助测试工具必背学习资料|AI 辅助测试工具]] —— 同类 AI 测试工具横向对照
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI 产品测试进阶路线（进阶版）]] —— 把安全扫描放进完整能力地图
- [[wiki/软件测试学习资料/09_AI测试基础学习资料|AI 测试基础]] —— 概念与场景铺垫

## 📎 源文件

- `.raw/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践.html`

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/软件测试学习资料/17_测试平台开发学习资料|17_测试平台开发学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/AI产品测试进阶路线与面试考点-进阶版|AI产品测试进阶路线与面试考点-进阶版]] — 标签关联：AI测试
- [[wiki/软件测试学习资料/09_AI测试基础学习资料|09_AI测试基础学习资料]] — Claude Code主题关联
- [[wiki/软件测试学习资料/14_AI辅助测试工具必背学习资料|14_AI辅助测试工具必背学习资料]] — Claude Code主题关联
- [[wiki/AI相关学习资料/OWASP-LLM-Top10-2025与大模型安全测试|OWASP-LLM-Top10-2025与大模型安全测试]] — 标签关联：AI测试
- [[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册|REA逆向工程MCP工具学习手册]] — 同目录知识群
- [[wiki/实体/browser-use|browser-use]] — Claude Code主题关联
- [[wiki/软件测试学习资料/12_LLM安全测试必背学习资料|12_LLM安全测试必背学习资料]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
