---
type: meta
title: "热缓存"
created: 2026-07-01
updated: 2026-12-02
---

# 最近上下文

## 最后更新
2026-12-02（第三轮）— 词频找缺口，补 5 页：Scion（实体）+ 混合检索与重排、提示词注入、代码覆盖率类型、
pytest fixture 作用域与层级（概念）。概念层达 21 页、实体层 17 页，关联段覆盖 163/163。

## 关键事实
- **规模**：`wiki/` 200 md（实体 17 + 概念 21）、`.raw/` 202 文件、`_attachments/` 79 文件；内容页 163，自动关联段全覆盖。
- **选题目靠词频，不靠感觉**：统计候选术语的「覆盖页数」与「有无专页」，只补「多页反复提及但无页」的（本轮据此补 fixture 30 页、覆盖率 23 页、重排 14 页）。
- **`check_raw_updates.py` 现在"无可藏"**：无静默排除，每个扫描到的文件都落进可见分桶（待更新 / 已同步 / 图片素材 / 未映射 / **已排除并附原因**）；**退出码非零 = 有内容未入账**。当前 `未映射 0`、`待更新 0`、退出码 `0` —— **覆盖率可证明为 100%**。
- **`scripts/rebuild_wiki_links.py` 已可整跑**（2026-12-02 修复 5 处根因）：`wiki_target()` 改为 vault 根基准、`link_for()` 恒输出 `[[wiki/完整路径|别名]]`、`append_log()` 插到 `# 知识库日志` 之后（不再把 frontmatter 挤到文件中部）、存在性判断由 `WIKI/` 改 `ROOT/`、`update_hot()` 默认**不再覆盖** `hot.md`（需显式 `--write-hot`）。新增 `--only links,catalog,...` 分步开关与 `normalize_basename_links()`（跳过代码围栏，不会改坏语法示例）。
- **`wiki-lock.sh` 在 Windows 上已可用**：根因是元锁依赖 Linux 专有的 `flock`（Git Bash 不带）→ 所有命令 rc=1 → PostToolUse 自动提交钩子判为"锁状态未知"→ **永远推迟提交**。已加 `mkdir` 原子互斥回退（保留 Linux flock 路径）。
- **`.raw/` 目录结构**：`.raw/AI相关学习资料/` 下按项目分子目录（`pi/`、`jev/`），**根目录不再保留同名副本**。检查器规则 4b 会按文件名回退匹配，故子目录内容仍能对上 `wiki/AI相关学习资料/` 的扁平页面。
- **`.obsidian/app.json` 的 `userIgnoreFilters` 已加入 `.raw/`**：Obsidian 端不再把 `.raw` 副本作为链接候选。⚠️ 但 `wiki-linkcheck.py` **不读 app.json**，它独立遍历文件系统，因此脚本报数只受「链接写法」影响，两件事要分开做。
- **vault 与工作区不同目录**：vault 根为 `D:\AI\Hermes\claude-obsidian`；`D:\AI\Hermes\learn` 只是工作区。
- **`obsidian_simple_search` 全库搜索会超限**：改用目录列举 + 定向读取。
- **Git 推送有两类独立故障**：① 链路不通（`Could not read from remote repository`）→ 走 `GIT_SSH_COMMAND="ssh"` / 正斜杠路径，见 [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|SSH 路径解析页]]；② 推送成功但**贡献图不亮** → 查 `user.email` 是否为账号下已验证邮箱、私有仓库是否勾选计入贡献，见 [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git 提交身份页]]。

## 最近变更
- 新建（5 页，第三轮）：[[wiki/实体/Scion|Scion]]、[[wiki/概念/混合检索与重排|混合检索与重排]]、[[wiki/概念/提示词注入|提示词注入]]、[[wiki/概念/代码覆盖率类型|代码覆盖率类型]]、[[wiki/概念/pytest fixture 作用域与层级|pytest fixture 作用域与层级]]
- 新建（32 页）：`wiki/实体/` 1 → 16（5 组织 / 2 人物 / 8 产品 / 2 工具）、`wiki/概念/` 1 → 17（原理 6 / 生成控制 2 / 检索 2 / Agent 协议 3 / 评测 3 / 元概念 1）
- 重建：`--only related` 刷新 **158 页** `## 🔗 自动关联索引`；`--only graph` 图谱配色 **27 组**（含实体、概念）；canvas / dashboard / lint-report 同步
- 修复：`write_dashboard()`、`write_lint_report()` 硬编码的 8 条缺 `wiki/` 前缀链接（每次生成都会注入 6 条断链）
- 新建（9 篇，同日上一轮）：`wiki/AI相关学习资料/` 下 Langfuse、验证才是产能、多模态与OCR、WeKnora、Super-agent、Cloudflare-security-audit-skill、AI-Infra-Guard、OWASP-LLM-Top10、DeepInfer
- 配图：18 张复制到 `_attachments/images/AI相关学习资料/{AI-Infra-Guard…,OWASP-LLM-Top10…,验证才是产能}/`
- 修复：`scripts/rebuild_wiki_links.py`（5 处根因 + 2 项新能力）；`.obsidian/app.json` 加 `.raw/`
- 批量改写：`--only links` 归一化 105 个文件 + 修 4 个死链文件；`--only catalog` 重建目录索引与主索引（孤儿页 9→0）
- 更新：`wiki/index.md`、`wiki/AI相关学习资料/index.md`（新增「AI 安全测试」「可观测与推理基础设施」等分组）、`wiki/log.md`、`wiki/hot.md`、`.raw/.manifest.json`（sources 52，`last_sync=2026-12-02`）
- 修正：`大模型核心原理` 面试考点薪酬区间 17-22K → 18-22K
- 历史（2026-10-16）：`.raw/` 去重 + 覆盖面补齐 100%，修掉检查器静默排除与 `wiki-lock` 在 Windows 上整体失效两个根因

## 归档实践要点（下次 ingest 直接照做）
- **先跑检查器，再动手**：`python scripts/check_raw_updates.py`；**退出码非零就是有内容没入账**。「未映射」才是待办，「图片素材」是正常归属。
- **检查脚本的输出是「候选集」不是「结论」**：批量建页前必须人工分类（上一次 74 项里只有 8 项真需处理）。
- **`.raw/` 引用绝不用 wikilink**：触发 git pathspec 歧义。全库约定是 frontmatter **纯字符串** `source: ".raw/..."`。
- **图片路径必须改写成相对路径**：`![alt](../../_attachments/images/<分类>/<子目录>/<file>)`；先把图复制到 `_attachments/images/<分类>/`。`_attachments/` 被 gitignore，图片**仅本地可见**。
- **子代理只写自己那一篇页**：索引 / `log` / `hot` / `manifest` 由主控统一收口。
- **HTML 源先转纯文本再交子代理**：`script/style/svg` 整块删除 → 块级标签换行 → `</td>` 换 `|`。100KB HTML 可压到 20–35KB 正文，子代理读得全、上下文还不爆。
- **图片先复制、再派活**：主控把配图复制到 `_attachments/images/<分类>/<子目录>/`，并把**一字不差的文件名清单**写进子代理 prompt，避免它猜路径。
- **批次末尾统一校验**：一次性检查 frontmatter 七字段 / `wiki/` 前缀 / 尾段 / 图片路径存在性，比逐篇目测快得多。
- **`wiki-linkcheck.py file` 必须传含 `wiki/` 前缀的完整路径**；有断链标注 ≠ 真有断链（脚本不剥离代码块与内外链接示例），必须看明细。
- **删除任何文件前先做哈希核验**，确认删除的是副本而非内容。
- **改一个旧页就顺手修它的链接**：老页面普遍使用裸 basename（Docker、Jenkins全攻略 这类），与 `.raw` 同名必然歧义；改页时一并换成「`wiki/` 完整路径 + 别名」的双竖线写法，成本极低——或者直接跑 `rebuild_wiki_links.py --only links` 批量归一化。

## 活跃线程
- 当前任务：概念层补全 + 全量重建已完成（32 个实体/概念页、158 页自动关联段、27 组图谱配色、dashboard/lint 重生）。
- **待主人决策**：
  1. **`Scion` / `TBox/ABox` / `changeset` 等仍无独立概念页**：它们目前只在长笔记内部解释，尚未达到「≥2 个页面反复解释」的建页阈值，可后续视需要补。
  2. **GitHub 侧两个开关需人工确认**：Settings → Emails 是否已验证提交邮箱、Contribution settings 是否已勾选 Include private contributions——脚本无法读取也无法代改。
  3. **概念页 `status: seed` 待升级**：17 页中多数可再补一两个实测数据或案例后转 `developing`。
- 已知残留（非阻塞）：`wiki-linkcheck.py` 报 断链 19 / 歧义 7，其中绝大多数是 **代码围栏内的语法示例**、`.raw` 自身文件与「学习 / 人脉」两个未建目录（Obsidian 不渲染为链接），非真实故障。
