---
type: meta
title: "热缓存"
created: 2026-07-01
updated: 2026-12-02
---

# 最近上下文

## 最后更新
2026-12-02 — 补录**「推送成功 ≠ 贡献被记录」**（Git 身份三层 + GitHub 两个网页端开关），并抽出工程经验页
[[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git 提交身份与 GitHub 贡献图]]。

## 关键事实
- **规模**：`wiki/` 154 md、`.raw/` 173 文件、`_attachments/` 61 文件。
- **`check_raw_updates.py` 现在"无可藏"**：无静默排除，每个扫描到的文件都落进可见分桶（待更新 / 已同步 / 图片素材 / 未映射 / **已排除并附原因**）；**退出码非零 = 有内容未入账**。当前 `未映射 0`、`待更新 0`、退出码 `0` —— **覆盖率可证明为 100%**。
- **`wiki-lock.sh` 在 Windows 上已可用**：根因是元锁依赖 Linux 专有的 `flock`（Git Bash 不带）→ 所有命令 rc=1 → PostToolUse 自动提交钩子判为"锁状态未知"→ **永远推迟提交**。已加 `mkdir` 原子互斥回退（保留 Linux flock 路径）。
- **`.raw/` 目录结构**：`.raw/AI相关学习资料/` 下按项目分子目录（`pi/`、`jev/`），**根目录不再保留同名副本**。检查器规则 4b 会按文件名回退匹配，故子目录内容仍能对上 `wiki/AI相关学习资料/` 的扁平页面。
- **`scripts/rebuild_wiki_links.py` 仍不可整跑**：其 `wiki_target()` 生成不带 `wiki/` 前缀的链接，且会整体覆盖本文件。需重排目录时只能 `import` 后单独调函数并先 `dry_run=True` 看差异，**绝不整跑**。
- **vault 与工作区不同目录**：vault 根为 `D:\AI\Hermes\claude-obsidian`；`D:\AI\Hermes\learn` 只是工作区。
- **`obsidian_simple_search` 全库搜索会超限**：改用目录列举 + 定向读取。
- **Git 推送有两类独立故障**：① 链路不通（`Could not read from remote repository`）→ 走 `GIT_SSH_COMMAND="ssh"` / 正斜杠路径，见 [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|SSH 路径解析页]]；② 推送成功但**贡献图不亮** → 查 `user.email` 是否为账号下已验证邮箱、私有仓库是否勾选计入贡献，见 [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git 提交身份页]]。

## 最近变更
- 更新：`wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md` —— 新增「推送成功 ≠ 贡献被记录」章节 + frontmatter + 源文件段；修掉断链 1 / 歧义 7
- 新建：`wiki/Codex/工程经验/Git提交身份与GitHub贡献图.md` —— 身份三层、`--reset-author`、`--force-with-lease`、GitHub 两开关、交付前自检
- 更新：`wiki/index.md`、`wiki/笔记/index.md`、`wiki/Codex/工程经验/index.md`、`wiki/log.md`、`.raw/.manifest.json`（`last_sync=2026-12-02`，sources 41 条）
- 历史（2026-10-16）：`.raw/` 去重 + 覆盖面补齐 100%，修掉检查器静默排除与 `wiki-lock` 在 Windows 上整体失效两个根因

## 归档实践要点（下次 ingest 直接照做）
- **先跑检查器，再动手**：`python scripts/check_raw_updates.py`；**退出码非零就是有内容没入账**。「未映射」才是待办，「图片素材」是正常归属。
- **检查脚本的输出是「候选集」不是「结论」**：批量建页前必须人工分类（上一次 74 项里只有 8 项真需处理）。
- **`.raw/` 引用绝不用 wikilink**：触发 git pathspec 歧义。全库约定是 frontmatter **纯字符串** `source: ".raw/..."`。
- **图片路径必须改写成相对路径**：`![alt](../../_attachments/images/<分类>/<子目录>/<file>)`；先把图复制到 `_attachments/images/<分类>/`。`_attachments/` 被 gitignore，图片**仅本地可见**。
- **子代理只写自己那一篇页**：索引 / `log` / `hot` / `manifest` 由主控统一收口。
- **`wiki-linkcheck.py file` 必须传含 `wiki/` 前缀的完整路径**；有断链标注 ≠ 真有断链（脚本不剥离代码块与表格），必须看明细。
- **删除任何文件前先做哈希核验**，确认删除的是副本而非内容。
- **改一个旧页就顺手修它的链接**：老页面普遍使用裸 basename（Docker、Jenkins全攻略 这类），与 `.raw` 同名必然歧义；改页时一并换成「`wiki/` 完整路径 + 别名」的双竖线写法，成本极低。

## 活跃线程
- 当前任务：本轮 ingest 已完成（笔记页更新 + 派生工程页新建 + 索引/日志/清单同步 + 链接校验）。
- **待主人决策**：
  1. **`wiki/实体/`、`wiki/概念/` 仍未扩充**：多次 ingest 累计约 30 个候选实体/概念页（Jev、browser-use、Scion、FAISS、HNSW、TBox/ABox、changeset…），均未新建。
  2. **`scripts/rebuild_wiki_links.py`** 仍需重写 `wiki_target()`（补 `wiki/` 前缀）并给 `update_hot()` 加保护才能恢复可用（主人自建技能已明令"绝不整跑"）。
  3. **GitHub 侧两个开关需人工确认**：Settings → Emails 是否已验证提交邮箱、Contribution settings 是否已勾选 Include private contributions——脚本无法读取也无法代改。
- 已知长期问题：全库仍有约 70 处 basename 歧义链接（`.raw` 同名导致），建议将 `.raw/` 加入 `.obsidian/app.json` 的 `userIgnoreFilters`。
