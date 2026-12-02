---
type: meta
title: "知识库日志"
created: 2026-07-01
updated: 2026-12-02
---

# 知识库日志

## [2026-12-02] build | 补齐 31 个实体/概念页，重生自动关联段与图谱配色

主人指令：处理 `wiki/实体/`、`wiki/概念/` 的空置，再重生自动关联段与图谱配色，最后提交推送。

### ① 实体层（15 个新页 + 既有 1 页）
- **组织**：[[wiki/实体/Anthropic|Anthropic]]、[[wiki/实体/DeepSeek|DeepSeek]]、[[wiki/实体/腾讯朱雀实验室|腾讯朱雀实验室]]、[[wiki/实体/Cloudflare|Cloudflare]]
- **人物**：[[wiki/实体/Andrej Karpathy|Andrej Karpathy]]（+ 既有 [[wiki/实体/Ward Cunningham|Ward Cunningham]]）
- **产品**：[[wiki/实体/Claude Code|Claude Code]]、[[wiki/实体/Codex|Codex]]、[[wiki/实体/Pi|Pi]]、[[wiki/实体/OMP|OMP]]、[[wiki/实体/Jev|Jev]]、[[wiki/实体/Langfuse|Langfuse]]、[[wiki/实体/browser-use|browser-use]]、[[wiki/实体/Faiss|Faiss]]
- **工具**：[[wiki/实体/JaCoCo|JaCoCo]]、[[wiki/实体/Playwright|Playwright]]

### ② 概念层（16 个新页 + 既有 1 页）
- **大模型原理**：[[wiki/概念/Transformer架构|Transformer 架构]]、[[wiki/概念/注意力机制|注意力机制]]、[[wiki/概念/Token与分词|Token 与分词]]、[[wiki/概念/词嵌入|词嵌入]]、[[wiki/概念/大模型训练三阶段|大模型训练三阶段]]、[[wiki/概念/幻觉|幻觉]]
- **生成控制**：[[wiki/概念/Top-k与Top-p采样|Top-k 与 Top-p 采样]]、[[wiki/概念/提示词工程与上下文工程|提示词工程与上下文工程]]
- **检索**：[[wiki/概念/RAG|RAG]]、[[wiki/概念/HNSW|HNSW]]
- **Agent**：[[wiki/概念/Agentic Loop|Agentic Loop]]、[[wiki/概念/MCP|MCP]]、[[wiki/概念/Agent Skill|Agent Skill]]
- **评测与风险**：[[wiki/概念/LLM评测|LLM 评测]]、[[wiki/概念/LLM-as-a-Judge|LLM-as-a-Judge]]、[[wiki/概念/Reward Hacking|Reward Hacking]]

统一约定：`status: seed`（只沉淀当前语料能确证的部分）、正文固定「一句话结论 → 定义 → 原理 → 常见误区 → 在本库中的位置 → 关联」，深度内容一律外链到既有长页，不在概念页复述。

### ③ 工序与两处修正
- **`sources:` 归一化**：子代理普遍把 `sources` 写成 `wiki/...` 路径，违反本库「`.raw/` 纯字符串、不用 wikilink」的约定。写了归一化脚本，按「该页自身 source → 同路径孪生 → `.md` 回退 `.html` → 语雀目录实为 `.raw/yuque/`」四级解析，共改写 **12 个文件**，全部落到真实存在的 `.raw` 文件。
- **关联原因逻辑重写**：原 `relation_reason()` 优先用共享 topic，而 `TOPIC_KEYWORDS` 里「AI」几乎命中一切页面 → 全库清一色「AI测试主题关联」，等于零信息。改为按证据具体度排序（特征标签 > 同目录 > 非泛化 topic > 兜底），重生后原因分布为：标签关联 309、同目录知识群 273、Claude Code 主题关联 201、UI 自动化 37、接口自动化 22……可读性明显提升。
- **图谱配色**：`实体` 与 `概念` 原本都是红系（`ff0000` / `b82e2e`），在新页大量入库后两块会糊成一片；把 `概念` 调为青色 `0099c6`，与实体红形成对比。

### ④ 执行与验证
- 子代理分 6 组并行（3 组实体 + 3 组概念）；其中 `con-sampling` 因网络超时中断，已交付 Top-k 与 RAG 两页，唤醒后续写 HNSW 与提示词工程两页补齐。
- 31 页全部通过校验：frontmatter 字段齐、`sources` 均为存在的 `.raw` 路径、无裸 basename、无失效链接、尾段齐全。
- `rebuild_wiki_links.py --only catalog,related,graph,canvas,dashboard,lint` + `--only related`（改逻辑后重生）：关联段改动 **129 个文件**，`hot.md` 未被动（保护生效）。
- 全库 `wiki-linkcheck.py scan`：**断链 19 / 歧义 7**，与治理前基线一致（新增 31 页未引入任何新问题）。
- 更新：[[wiki/实体/_index|实体索引]]、[[wiki/概念/_index|概念索引]]、`wiki/hot.md`。

## [2026-12-02] 补全概念层 | 新建 32 页实体/概念 + 全库自动关联段与图谱配色重建

主人指令：处理空置的 `wiki/实体/`、`wiki/概念/`，并重建自动关联段与图谱配色，完成后提交推送。

### ① 实体层：1 → 16 页
- **人物（2）**：[[wiki/实体/Ward Cunningham|Ward Cunningham]]（既有）、[[wiki/实体/Andrej Karpathy|Andrej Karpathy]]——LLM Wiki 模式提出者
- **组织（4）**：[[wiki/实体/Anthropic|Anthropic]]、[[wiki/实体/DeepSeek|DeepSeek]]、[[wiki/实体/腾讯朱雀实验室|腾讯朱雀实验室]]、[[wiki/实体/Cloudflare|Cloudflare]]
- **产品（8）**：[[wiki/实体/Claude Code|Claude Code]]、[[wiki/实体/Codex|Codex]]、[[wiki/实体/Pi|Pi]]、[[wiki/实体/OMP|OMP]]、[[wiki/实体/Jev|Jev]]、[[wiki/实体/Langfuse|Langfuse]]、[[wiki/实体/browser-use|browser-use]]、[[wiki/实体/Faiss|Faiss]]
- **工具（2）**：[[wiki/实体/JaCoCo|JaCoCo]]、[[wiki/实体/Playwright|Playwright]]

### ② 概念层：1 → 17 页
- **大模型原理（6）**：[[wiki/概念/Transformer架构|Transformer 架构]]、[[wiki/概念/注意力机制|注意力机制]]、[[wiki/概念/Token与分词|Token 与分词]]、[[wiki/概念/词嵌入|词嵌入]]、[[wiki/概念/大模型训练三阶段|大模型训练三阶段]]、[[wiki/概念/幻觉|幻觉]]
- **生成控制（2）**：[[wiki/概念/Top-k与Top-p采样|Top-k 与 Top-p 采样]]、[[wiki/概念/提示词工程与上下文工程|提示词工程与上下文工程]]
- **检索与知识（2）**：[[wiki/概念/RAG|RAG]]、[[wiki/概念/HNSW|HNSW]]
- **Agent 与协议（3）**：[[wiki/概念/Agentic Loop|Agentic Loop]]、[[wiki/概念/MCP|MCP]]、[[wiki/概念/Agent Skill|Agent Skill]]
- **评测与质量（3）**：[[wiki/概念/LLM评测|LLM 评测]]、[[wiki/概念/LLM-as-a-Judge|LLM-as-a-Judge]]、[[wiki/概念/Reward Hacking|Reward Hacking]]
- **元概念（1）**：[[wiki/概念/wiki一词与Wiki知识库|wiki 一词与 Wiki 知识库]]（既有）

分层原则：实体页只回答「是什么 / 谁在做 / 在库里出现在哪」；概念页只做「定义 / 原理 / 误区」。深度内容一律外链到既有长页，**不复述**。`status: seed` 表示定义已成型、细节待补。

### ③ 自动关联段与图谱配色
- `rebuild_wiki_links.py --only related` → **158 个页面**重建 `## 🔗 自动关联索引` 托管段
- `--only graph` → 图谱 `colorGroups` **27 组**，新增 `path:wiki/实体`、`path:wiki/概念` 配色
- `--only canvas,dashboard,lint` → overview canvas、仪表盘、`lint-report-2026-12-02` 一并重生
- `--only catalog` → 2 个目录索引 + 主索引 AUTO 段重排，32 个新页全部纳入

### ④ 顺带修掉两处脚本根因
`write_dashboard()` 与 `write_lint_report()` 里**硬编码了 8 条缺 `wiki/` 前缀的链接**（`[[index|索引]]`、`[[语雀/index|…]]`、`[[元数据/dashboard]]` 等），每次生成都会往全库注入 6 条断链。已改为全路径写法，重生后断链回到基线。

- 验证：`wiki-linkcheck.py scan` **断链 19 / 歧义 7**（均为代码围栏示例与规划目录，非真实故障）；`check_raw_updates.py` 待更新 0 / 未映射 0；32 页逐篇校验 frontmatter + 链接 + sources 全部通过。
- 关键洞察：**概念层不是「再写一遍长笔记」**，而是把散落在多处、每次都要临时解释的术语，收敛成可被引用一次的最小定义单元。判断标准不是「有多少内容可写」，而是「有没有 ≥2 个页面在重复解释它」。

## [2026-12-02] ingest + fix | 摄入 9 篇 AI 资料；修复链接重建脚本；歧义 73→7

主人三条指令：① `.raw/AI相关学习资料` 全部更新到 wiki；② 修 `scripts/rebuild_wiki_links.py`；③ 说清并处理 73 处 basename 歧义。

### ① 摄入（9 篇新源 → 9 个 wiki 页 + 18 张配图）
- 源清单：[[wiki/AI相关学习资料/Langfuse开源LLM可观测平台学习资料|Langfuse]]（另有同源 .md）、[[wiki/AI相关学习资料/验证才是产能-ClaudeCode验证体系精读与落地|验证才是产能]]、[[wiki/AI相关学习资料/多模态与OCR-大模型基础知识与常见误区|多模态与OCR]]（另有同源 .md）、[[wiki/AI相关学习资料/WeKnora项目调研与E9结合方案|WeKnora]]、[[wiki/AI相关学习资料/Super-agent设计探索与AI测试落地|Super-agent]]、[[wiki/AI相关学习资料/Cloudflare-security-audit-skill项目解析与学习报告|Cloudflare security-audit skill]]、[[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard]]、[[wiki/AI相关学习资料/OWASP-LLM-Top10-2025与大模型安全测试|OWASP LLM Top10]]、[[wiki/AI相关学习资料/DeepInfer推理框架深度分析与AI测试价值|DeepInfer]]。
- 7 篇 HTML 源先转纯文本再读（脚本抽取 `script/style/svg` 后按块级标签换行），避免子代理在百万级 HTML 标签里消耗上下文。
- 配图 18 张复制到 `_attachments/images/AI相关学习资料/{AI-Infra-Guard…,OWASP-LLM-Top10…,验证才是产能}/`，页内用相对路径引用；`check_raw_updates` 已按「被引用即视为已收录」计入。
- 顺序：主控先复制图片、给出 frontmatter/链接/图片三段铁律，再分派 6 个子代理各写 1–2 页，索引与清单由主控统一收口。9 篇一次校验通过（frontmatter 七字段、`wiki/` 前缀链接、尾段、图片路径全部合规）。
- 顺带修正：[[wiki/AI相关学习资料/大模型核心原理|大模型核心原理]] 的面试考点薪酬区间 `17-22K` → `18-22K`（源文 2026-10-22 微调，wiki 未跟进）。

### ② `scripts/rebuild_wiki_links.py` 修复（5 处根因）
1. **`wiki_target()` 以 `wiki/` 为基准** → 改为以 **vault 根**为基准，产出 `wiki/笔记/Docker` 而非 `笔记/Docker`。这是此前「跑一次就退化成裸链接」的总根因。
2. **`link_for()` 输出裸 basename**（文件名唯一时）→ 改为**恒定**输出 `[[wiki/完整路径|别名]]`。
3. **`update_hot()` 整体覆盖热缓存** → 加 `--write-hot` 开关，**默认不动** `hot.md`。
4. **`append_log()` 把新条目拼在文件最前面** → 导致 frontmatter 被挤到文件中部（这就是 2026-12-02 上午手工修过的那个「frontmatter 错位」的真凶）。改为插入到 `# 知识库日志` 标题之后。
5. **存在性判断用 `WIKI / target`** → target 变成 vault 相对路径后必须用 `ROOT / target`，否则 canvas 与目录索引判定全部失真。
- 新增 `normalize_basename_links()`：把可唯一解析的裸短链接改写为「`wiki/` 完整路径 + 别名」的双竖线写法，**跳过代码围栏与行内代码**（文档里教 wikilink 语法的示例因此不会被改坏）。
- 新增 `--only links,catalog,related,graph,canvas,log,dashboard,lint` 分步开关，可只跑需要的步骤。

### ③ 歧义治理（实测数据）
- 处置前：`wiki-linkcheck.py scan` → **断链 81 / 歧义 73**（40 个唯一链接名）。
- 处置后：**断链 27 / 歧义 7**。
- 手段 A：`.obsidian/app.json` 的 `userIgnoreFilters` 加入 **`.raw/`** —— 治 Obsidian 端「点链接跳到 .raw 副本」。
- 手段 B：实跑 `rebuild_wiki_links.py --only links` 归一化 **105 个文件**、修复 4 个死链文件；再 `--only catalog` 重建 23 个目录索引 + 主索引（孤儿页 9 → 0）。
- **关键认知**：`userIgnoreFilters` 只影响 Obsidian 自身解析，`wiki-linkcheck.py` 是独立遍历文件系统、不读 app.json —— 两种手段各治一头，只做 A 时脚本报数不会下降。
- 残留 7 处歧义的真实成因：其中 5 处位于**代码围栏内**（目录树示意图与 markdown 示例，Obsidian 根本不渲染为链接），1 处 `[[数据结构]]` 只存在于 `.raw/yuque/` 自身、1 处为历史 lint 报告正文。
- 残留 27 处「断链」绝大多数是 `hot.md`/语法教学页里**用反引号包裹的示例**（`[[...]]`、`[[X]]`、`[[a/b]]`），检查器不剥行内代码，属误报。

### ④ 收尾
- 更新：[[wiki/index]]（AUTO 段全量重排，9 篇自动纳入）、[[wiki/AI相关学习资料/index]]（新增 5 个主题分组：安全测试 / 可观测与推理基础设施等）、`wiki/hot.md`、`.raw/.manifest.json`（12 条登记，`last_sync=2026-12-02`，sources 52）。
- 验证：`check_raw_updates.py` → **待更新 0 / 未映射 0 / 已同步 120 / 图片 79**；9 篇新页逐篇校验 0 问题。
- 教训：**修检测/重建工具，比修内容更根本**。同一个 73 处歧义，人工改写要动 105 个文件且下次还会复发；把 `link_for()` 的生成规则改对，一次跑完且不再回退。

## [2026-12-02] ingest | 补录「推送成功 ≠ 贡献被记录」，抽出 Git 身份工程经验页

- 来源：`.raw/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md`（主人 2026-12-02 14:43 追加一章；`check_raw_updates.py` 报 `待更新 1`）
- **更新页**：[[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录]] —— 原文写到 `git push` 成功即收尾，实际只走了 80%；新增 §补充（2026-12-02）：提交者邮箱为 `dengwanpeng`（非合法邮箱格式）→ GitHub 匹配不上账号 → 头像灰、贡献图不亮。补入「Git 身份三层（system < global < **local**）」、`--show-origin` 排查法、三件修复动作、GitHub 侧两个开关（Emails 验证 + Include private contributions）。时间线补一行，启发补第 5 条「『成功』要定义到终态」。
- **新建派生页**：[[wiki/Codex/工程经验/Git提交身份与GitHub贡献图]] —— 把可复用的部分独立成 reference 页（现象 / 三层根因 / 三件修复 / 命令速查 / 交付前自检 / 五条常见误区），与既有的 [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避]] 构成「推送连不上 → 推送连上了但不归属」的前后两段。
- **顺带修链接**：该笔记页原有 断链 1 / 歧义 7 —— `Codex/工程经验/…` 缺 `wiki/` 前缀导致断链；Docker、Jenkins全攻略、Git SSH …、个人档案、AI产品测试…-进阶版 这五处因 `.raw` 同名而歧义。全部改为「`wiki/` 完整路径 + 别名」的双竖线写法；`wiki/Codex/工程经验/index.md`、`wiki/笔记/index.md`、`wiki/index.md` 中的裸链接同步修正。
- 更新：[[wiki/index]]、[[wiki/笔记/index]]、[[wiki/Codex/工程经验/index]]、`wiki/hot.md`、`.raw/.manifest.json`（登记 `status: updated`，`last_sync=2026-12-02`）。
- 关键洞察：**「命令成功」和「结果生效」之间常隔着非技术关卡**。`git push` 的返回码、SSH 认证、网络连通全都正常，卡住的是「邮箱是否已验证」「私有仓库是否勾选计入贡献」这两项只有网页端能改的设置——自动化能验证到边界，**边界之外必须给出人工自检清单**。

## [2026-10-16] fix | 去重 `.raw/`、补全覆盖面、修两个静默故障的根因

- 触发：主人三条指令 —— ① 删除完全相同的文件，只保留子目录内容；② raw 内容全部要建立 wiki；③ 查明根因并修复。
- **① 去重**：`.raw/AI相关学习资料/` 根目录 5 个文件与 `pi/` 子目录**逐字节相同**（md5 逐一核验，非仅比大小），删除根目录副本、保留 `pi/`（该目录是主人按项目重组 `.raw/` 的新结构，mtime 与会话同期）。同步改向全部引用：5 篇 wiki 页的 `source:` / `sources:`、`wiki/AI相关学习资料/index.md` 源文件清单、`.raw/.manifest.json` 的 5 个键。全 `.raw/` 哈希查重确认**别无其他重复对**（另发现 1 对同图不同名的 MCP 架构图，属两篇源各自引用的合理复用，不删）。5 个删除文件均已入 git 历史，可恢复。
- **② 覆盖面**：改造后的检查器暴露出**唯一真正被漏掉的 raw 文件**——`.raw/claude-obsidian-ecosystem-research.md`（288 行，2026-04-08 的 Claude+Obsidian 生态调研，已被 [[wiki/来源/LLM Wiki模式]] 与 [[wiki/概念/wiki一词与Wiki知识库]] 当作 `sources:` 引用，却**自己没有 wiki 页**）。补建 [[wiki/来源/claude-obsidian生态调研]]（四条技术路线、4 个同类项目、10 条设计模式 × 本 vault 缺口对照表）。此后 `未映射 0`，**覆盖率可证明为 100%**。
- **③ 根因 1 —— 检查器有"静默排除"**（这是漏收录能长期潜伏的机制）：`check_raw_updates.py` 的 `should_skip()` 用一张硬编码清单静默排除了 `assets/`/`screenshots/`/`data/`/`transcripts/` **以及 `claude-obsidian-ecosystem-research.md`**。被排除的文件既不在"已同步"也不在"未映射"——**从报告里彻底消失**。修复：`should_skip` → `exclusion_reason()`，**每个扫描到的文件都落进可见分桶**（待更新 / 已同步 / 图片素材 / 未映射 / **已排除并附原因**）；图片单独成桶（它们不单独建页，wiki 归属就是引用它们的页面）；**退出码改为"有内容未入账即非零"**，可用于工作流门禁——这正是原先缺失的闭环信号。
- **③ 根因 2 —— `wiki-lock.sh` 在 Windows 上整体失效**：`.vault-meta/hook.log` 里堆满 `wiki-lock list failed rc=1; deferred auto-commit`。追查到 `flock: command not found`——脚本第 156 行的元锁用了 **Linux 专有的 `flock`**，Git Bash / MSYS 不带。后果是**双重静默故障**：所有 `wiki-lock` 命令失败，且 PostToolUse 自动提交钩子把"锁查询失败"读作"锁状态未知"，于是**永远推迟提交**——自动提交在这台机器上已静默死亡。修复：保留 Linux 上 flock 路径不变，新增 **`mkdir` 原子互斥回退**（含 5s 超时与崩溃持有者的 stale 回收）。验证 `list`/`acquire`/`release` 全部 rc=0。
- 附带修复：`find_wiki()` 规则 6（`FILENAME_MAP`）此前对 **`.raw/` 根目录级**文件必然失败（会去 walk 一个不存在的"分类目录"），改为回退搜索整个 `wiki/`；新增 `claude-obsidian-ecosystem-research` 映射条目。
- 更新：[[wiki/index]]、[[wiki/来源/_index]]、[[wiki/元数据/dashboard]]、`wiki/hot.md`、`.raw/.manifest.json`（`last_sync=2026-10-16`，sources 40 条）。
- 安全处置：根因 2 修好意味着**自动提交重新激活**，而主人并未要求提交 → 用钩子自带的 `.vault-meta/auto-commit.disabled` 开关在会话期间按住提交，**收尾时撤销**，避免产生一笔卷入上个会话遗留改动的通用提交。
- 关键洞察：**两个故障的共同形态是"沉默"**——静默排除让内容失踪，`rc=1` 让自动化停摆，两者都不报错、不阻塞、不留用户可见痕迹。**能被静默容忍的失败，一定会长期存在。**

## [2026-10-15] check + ingest | 补齐 8 份 AI 学习资料、新建「学习简图」分类、修复检查器假阳性

- 触发：执行 Wiki 检查，收录未纳入 wiki 的文件。
- 检查：`scripts/check_raw_updates.py` 扫描 178 个文件 → 待更新 0 / 已同步 100 / 未映射 74 / 跳过 4。**74 项经人工核对拆为三类**：真未收录 8 篇 md、脚本假阳性 33 项、孤儿素材 3 项。
- 新建页面（`wiki/AI相关学习资料/`，7 篇）：[[wiki/AI相关学习资料/RAG的流程与应用]]、[[wiki/AI相关学习资料/REA逆向工程MCP工具学习手册]]、[[wiki/AI相关学习资料/Ontology本体工程从概念到企业流程与测试流程落地]]、[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计]]、[[wiki/AI相关学习资料/AI工具资源占用沟通与面试应答]]、[[wiki/AI相关学习资料/Jev决策模型(System One)学习参考资料]]、[[wiki/AI相关学习资料/Jev用于UI自动化测试可行性分析与AI测试工具横向对比]]、[[wiki/AI相关学习资料/TypeSafe_Jev国内使用指南(官网导航+四条接入路径+实测连通性)]]（共 8 篇）。
- 新建分类：`wiki/学习简图/`（[[wiki/学习简图/数据结构总览]] + [[wiki/学习简图/_index]]）——把 `.raw/学习简图/` 下的「一图流」思维导图翻译成**可检索的结构**（内嵌原图 + 文字速查表）。
- 孤儿素材归位：`.raw/AI相关学习资料/images/raw_p4_xref182/183.png` 经看图确认是 Transformer 原论文 Figure 2 的「缩放点积注意力流程」与「多头注意力结构」，接入 [[wiki/AI相关学习资料/大模型核心原理]] §3.3（该节此前无配图）。
- 新建素材：38 张配图复制至 `_attachments/images/AI相关学习资料/{RAG的流程与应用,REA逆向工程MCP工具学习手册,Ontology本体工程,Anthropic源代码控制系统重设计}/`；1 张思维导图复制至 `_attachments/images/学习简图/`。`_attachments` 由 22 → 61 个文件。
- **检查器修复（`scripts/check_raw_updates.py`）**：① Windows 控制台 GBK 编码下 emoji 触发 `UnicodeEncodeError` 直接崩溃 → 启动时 `reconfigure(encoding='utf-8')`；② 新增规则 4b「同分类内按文件名回退匹配」——消除 `pi/` 拍平导致的 5 项假阳性（原始 33 项假阳性中，另 28 项由新增的图片引用判定消除）；③ 图片改判为「**被 wiki 页引用即视为已收录**」，同时能反向抓出「复制了却无人引用」的孤儿附件。修后报告：**未映射 0 / 待更新 0**。
- 校验：`wiki-linkcheck.py` 逐文件检查 8 篇新页 + 2 篇学习简图页 + 2 篇改动页，**断链 0、歧义 0**；38 + 7 处图片路径逐条 `[ -f ]` 验证存在；检查器单元行为测试 6/6 通过（确认放宽后仍能报出"不存在的图片/未收录文档"）。
- 更新：[[wiki/index]]（新增「学习简图」板块 + AI 分类 8 项 + 全量目录）、[[wiki/AI相关学习资料/index]]（20 页目录重排 + 源文件 8 条）、[[wiki/元数据/dashboard]]、`.raw/.manifest.json`（9 条新源登记，`last_sync=2026-10-15`）。
- 关键洞察：**检查脚本负责「召回」，人工核对负责「精确」**。74 项未映射里真正需要处理的只有 8 项（11%）；若照脚本输出批量建页，会为 5 个逐字节重复文件建 5 个冗余页、为 33 张已引用图片建页。**修检测器比改内容布局更根本**——否则每次检查都要人肉筛掉同一批假阳性，检查本身失去可信度。
- 源文件自身问题（已在页内用 `[!gap]` 标注，未静默沿用）：① `RAG的流程与应用` §7.1/§5.3 称 HNSW「三个坑」但实列 4 项，页面按事实表述为四项；② `Ontology本体工程` 中 Palantir 量化数据为厂商自述且 NHS FDP 案例有实质争议；③ `Anthropic源代码控制系统重设计` 中「CI 检出 175 秒」与「31 秒→3.5 秒」两处口径并存，未说明是否不同时期。
- **遗留（未处理，需主人决策）**：① `.raw/AI相关学习资料/pi/` 下 5 个文件与根目录**逐字节相同**（冗余副本，未删除）；② `scripts/rebuild_wiki_links.py` 仍不可整体运行——其 `wiki_target()` 生成不带 `wiki/` 前缀的链接，且会**整体覆盖 `wiki/hot.md`**；本次仅以 `import` 方式调用其 `update_root_index()` 做差异预览，**最终未运行**（预览显示它会把手写目录里的 `[[wiki/AI相关学习资料/X|X]]` 降级为裸链接 `[[X]]`，故改为手工维护目录）；③ 全库仍有约 70 处 basename 歧义链接（`.raw` 同名导致）。

## [2026-09-23] archive + ingest | wiki 概念问答归档（首次贯通问答闭环）

- 来源：`.raw/笔记/2026-09-23_wiki一词与Wiki知识库.md`（WorkBuddy 会话原始记录）
- 归档问答：[[wiki/问答/2026-09-23_wiki一词与Wiki知识库|wiki、wiki技术、Wiki知识库三者关系]]
- 创建的页面：[[wiki/概念/wiki一词与Wiki知识库]]、[[wiki/来源/LLM Wiki模式]]、[[wiki/对比/LLM Wiki与chunk-first RAG对比]]、[[wiki/实体/Ward Cunningham]]、[[wiki/笔记/2026-09-23_wiki一词与Wiki知识库]]、[[wiki/概念/_index]]
- 更新的页面：[[wiki/index]]、[[wiki/笔记/index]]、[[wiki/元数据/dashboard]]、[[wiki/问答/_index]]、[[wiki/实体/_index]]、[[wiki/对比/_index]]、[[wiki/来源/_index]]
- 关键洞察：**本 vault 第一个归档问答，「好答案写回 wiki 形成复利」这一环首次跑通**。此前 `wiki/问答/` 自 2026-07-01 创建以来一直为空——知识在聊天中产生却从未沉淀，正是 Karpathy 所指的「不累积」问题的具体表现。
- 概念层结论：`wiki` 三层含义（单词 → 技术 → 知识库）构成单向链，**单词命名技术，技术生产知识库**；本 vault 属 Karpathy LLM Wiki 模式（三层架构 + ingest/query/lint）。
- 附带纠正三条环境事实：① vault 根为 `D:\AI\Hermes\claude-obsidian`（非工作区 `learn`）；② `.raw/` 源引用**不能用 wikilink**（触发 git pathspec 歧义），全库约定为 frontmatter 纯字符串；③ `obsidian_simple_search` 全库搜索会因返回量超限而失败，须改用目录列举 + 定向读取。
- 流程修正：`.raw/笔记/X.md` 须 1:1 映射到 `wiki/笔记/X.md`（`check_raw_updates.py` 对 `笔记/`、`Codex/` 走同路径直接映射），仅建 `wiki/问答/` 会被判「未映射」且静默不报错 → 已补齐笔记页。
- 校验结果：`wiki-linkcheck.py` 逐文件校验新页**歧义 0**；`git show HEAD` 差集确认**新引入断链 0**，并修复 `dashboard.md` 既有断链 5 处；`check_raw_updates.py` **待更新 0**。
- 核实动作：词源与 LLM Wiki 模式事实经在线检索复核（检索日期 2026-09-23）。

## 2026-09-10 - 摄入 | 11 份新学习资料（AI + 测试开发）

- 新增源：`.raw/AI相关学习资料/` 9 份（大模型核心原理、大模型必学基础知识、AI编码Agent五工具对比分析报告、OMP使用手册、OMP的设计经验、Pi的AI设计经验、Pi源码精读顺序清单、测试开发如何使用DSH、Graph Engineering从概念到测试落地）。
- 新增源：`.raw/测试开发相关学习资料/` 2 份（Flask-DRF与Java后端框架对照学习、JaCoCo代码覆盖率工具从入门到工程落地）。
- 新建分类目录 `wiki/测试开发相关学习资料/`（2 页面 + index）。
- `wiki/AI相关学习资料/` 由 3 页扩充至 12 页；新增 images 素材 25 张，复制至 `_attachments/images/AI相关学习资料/`，页面以相对路径引用。
- **架构修正**：`Pi与AI编程Agent对比分析` 由「5 包架构」更正为「9 包架构」（`agent`/`evals`/`coding-agent`/`protocol`/`server`/`ai`/`tui`/`client`/`session-backends/sqlite-node`），并清除全文 `pi-telemetry` 旧包名；同页 6 条 basename 歧义链接改为 `[[wiki/完整路径|别名]]`。
- 更新：`wiki/AI相关学习资料/index.md`、`wiki/index.md`、`wiki/hot.md`、`.raw/.manifest.json`（11 条新源登记，`last_sync=2026-09-10`）。
- 验证：`check_raw_updates.py` 待更新 **0**（已同步 99 / 未映射 23 均为图片素材）；`wiki-linkcheck.py` 对 14 个新增及更新页面检查，**断链 0、歧义 0**。
- 遗留：全库仍有约 70 处 basename 歧义链接（`.raw` 同名导致），建议将 `.raw/` 加入 `.obsidian/app.json` 的 `userIgnoreFilters`；**`scripts/rebuild_wiki_links.py` 实时模式暂不可用**，其内部以 `wiki/` 为 vault 根，会破坏 `[[wiki/...]]` 链接。

## 2026-08-27 - 重建 Wiki 链接索引

- 扫描 `wiki/` 全部 Markdown 页面。
- 刷新主索引、目录索引、页面级自动关联索引。
- 更新 Obsidian 图谱颜色分组、仪表盘和概览 Canvas。
- 生成 `[[wiki/元数据/lint-report-2026-08-27|链接健康报告]]`。

## [2026-08-13] 修复 | 关联分析.md 断链归零

- 文件：`wiki/语雀/关联分析.md`
- 问题：17 条 wikilink 写成路径式 `[[语雀/.../X]]`，缺 `wiki/` 前缀；vault 根为项目根，文件实位于 `wiki/` 下，Obsidian 按路径解析失败。
- 核实：17 条断链目标 wiki 页面**全部已存在**（非缺页），`.raw/yuque/` 另有同名源文件。
- 修复：25 处链接补 `wiki/` 前缀改为 `[[wiki/语雀/.../X]]`；`[[学习/_index]]`（无对应页）改指向真实存在的 `[[wiki/语雀/learning/index|学习目录]]`。
- 验证：路径式断链归零。
- 遗留：basename 链接因 `.raw/yuque` 与 `wiki/语雀` 同名存在歧义（全库问题），建议后续全库链接语法扫描。
- 新增工具：`scripts/wiki-linkcheck.py`（图谱 / 断链 / 孤儿页扫描）。

## 2026-07-08 - 重建 Wiki 链接索引

- 扫描 `wiki/` 全部 Markdown 页面。
- 刷新主索引、目录索引、页面级自动关联索引。
- 更新 Obsidian 图谱颜色分组、仪表盘和概览 Canvas。
- 生成 `[[wiki/元数据/lint-report-2026-07-08|链接健康报告]]`。

## [2026-07-01] 初始化 | 知识库创建
- 模式：D — 个人知识库
- 创建：完整文件夹结构、核心文件、模板
- 创建页面：概览、索引、日志、热缓存、各领域索引
- 关键洞察：知识库已就绪，等待第一批导入。
- 文件夹中文化：目标、学习、人脉、领域、资源、来源、实体、概念、对比、问答、元数据
