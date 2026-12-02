---
name: wiki-sync-commit
description: 将 .raw/ 中新增或修改的源文件摄入 claude-obsidian vault 的 wiki/ 目录，维护索引与清单，验证链接健康后提交并推送 git。当用户说「更新Wiki」「同步知识库」「把新文件加入wiki」「提交并push」时使用。
agent_created: true
---

# Wiki 同步与提交（claude-obsidian vault 专用）

## 适用场景

用户要求「更新 Wiki」「把新增文件加入 wiki」「同步知识库并提交 push」时执行。目标是完成
**raw → wiki 摄入 → 索引维护 → 链接验证 → commit/push** 全链路。

## 前置必读（不可跳过）

1. 读取上一轮的工作记忆（`.workbuddy/memory/` 最新日期文件 + `MEMORY.md`），确认既有约定。
2. **链接语法铁律**：本 vault 的 vault 根 = 项目根，`wiki/` 下文件的链接**必须**写成
   `[[wiki/完整路径|别名]]`。写 basename（`[[X]]`）因 `.raw/` 存在同名文件会产生歧义。
3. **`scripts/rebuild_wiki_links.py` 已于 2026-12-02 修好，可整跑**（历史禁令已解除）。
   但 `wiki/hot.md` 默认仍**不会**被覆盖（需显式 `--write-hot`）；`hot.md` 由人工维护，
   一般不要加该开关。建议用 `--only links,catalog` 分批执行，避免一次改动过宽。

## 执行步骤

### 1. 确定待摄入源文件

```bash
"C:/Users/admin/.workbuddy/binaries/python/versions/3.13.12/python.exe" scripts/check_raw_updates.py
```

- `■ 待更新文件` = 已映射但 raw 比 wiki 新（需重新摄入）
- `■ 未映射到 wiki` = 新文件（图片素材也会出现在此，属正常）
- `■ 未映射 = 0` 且 `退出码 0` 才算覆盖率完整

### 2. 通读源文件（HTML 先转纯文本）

**不要再让子代理直接读 100KB 级 HTML**——先抽取正文，可压到 20–35KB：

```
抽取规则：删 script/style/svg 整块 → <br> 换行 → 块级闭合标签换行
          → </td> 换成 " | " → 去标签 → html.unescape → 压缩空行
```

产出存到 `.tmp_ingest/<源名>.txt`（**收尾时删除该目录，切勿入库**）。

> ⚠️ **Windows 环境坑**：在 Bash 的 heredoc 里写内联 Python，`\n`、`\s` 等反斜杠转义
> 可能被改写成 `/n`、`/s`，导致写出的文件出现 `related:/n` 这类畸形内容、或正则静默不匹配。
> **含反斜杠的脚本一律用 Write 工具落成 `.py` 文件再执行**，不要在 heredoc 里内联。

### 3. 处理图片

- 将源图复制到 `_attachments/images/<分类>/`，**镜像源目录结构**。
- 页面中用相对路径引用：`../../_attachments/images/<分类>/<子目录>/<文件名>`。
- 图片**先复制**，再把**一字不差的文件名清单**写进子代理 prompt，避免它猜路径。
- 注意：`_attachments/` 被 `.gitignore` 排除，图片**仅本地可见**；源图随 `.raw/` 入库。

### 4. 生成 wiki 页面

frontmatter 模板（七字段齐全，校验器按此判定）：

```yaml
---
type: note | comparison | reference | index
title: "页面标题"
source: ".raw/<分类>/<源文件名>"
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags:
  - 标签
status: live
related:
  - "[[wiki/<分类>/<相关页>]]"
---
```

正文要求：`# 标题` → `> **一句话定义**：…` → 核心命题 → 分章节正文（保留源文关键表格 /
代码块 / mermaid 代码块，mermaid 用 ```mermaid 围栏、不要转图）→ 文末固定两段
`## 🔗 关联文档`（`[[wiki/...]]` 链接）与 `## 📎 源文件`（`.raw/...` 纯字符串路径）。

**大批量时用子代理并行**：主控先复制图片 + 定稿三段铁律（frontmatter / 链接 / 图片），
再分派子代理各写 1–2 页；**索引 / `log` / `hot` / `manifest` 一律由主控统一收口**。
派活时必须给定「可关联的既有页面清单」，否则子代理会编造不存在的路径。

### 5. 批次校验（子代理交回后立刻做）

一次性脚本检查每篇新页：frontmatter 七字段齐否、`source` 是否存在、链接是否全为
`wiki/` 前缀、图片相对路径是否存在、文末两段是否齐。缺 `related` 时从 `## 🔗 关联文档`
推导补写，比逐篇目测快得多。

### 6. 维护索引与清单

- 目标目录 `index.md`：更新 `📄 页面索引`、`🔗 关联文档`、`源文件`；
  `AUTO-CATALOG` 段交给 `rebuild_wiki_links.py --only catalog` 生成，**不要手写**。
- `wiki/index.md`：手写分组章节 + 让脚本重生 `AUTO-CATALOG` 全量段。
- `wiki/hot.md`：手工重写「最后更新 / 关键事实 / 最近变更 / 活跃线程」。
- `wiki/log.md`：**在 `# 知识库日志` 标题之后、最旧条目之前插入**新条目（新→旧排列）。
- `.raw/.manifest.json`：为每个新源添加 `{ingested, status: created, wiki_path}`；
  修改过的源置 `status: "updated"`；同步更新顶层 `last_sync`。
  （注：`check_raw_updates.py` 按路径与 mtime 判定、**不读 manifest**，manifest 属人工台账。）

### 7. 链接治理（推荐顺手做）

```bash
# ① Obsidian 端：让 .raw/ 不出现在链接候选里
#    .obsidian/app.json → userIgnoreFilters 加入 ".raw/"
# ② 批量归一化裸 basename（跳过代码围栏，不会改坏语法示例）
".../python.exe" scripts/rebuild_wiki_links.py --only links
# ③ 重建目录索引与主索引（顺带把孤儿页收敛）
".../python.exe" scripts/rebuild_wiki_links.py --only catalog
```

⚠️ **两件事治两头，不能互相替代**：`userIgnoreFilters` 只影响 Obsidian 自身解析；
`wiki-linkcheck.py` 是独立遍历文件系统、**不读 app.json**，脚本报数只受链接写法影响。

### 8. 验证（必做）

```bash
# 同步性：待更新 / 未映射 均应为 0，退出码 0
".../python.exe" scripts/check_raw_updates.py

# 逐文件链接检查，末行应为「断链 0 / 歧义 0」
for f in "<新增/更新页面相对路径>"; do
  ".../python.exe" scripts/wiki-linkcheck.py file "wiki/$f" 2>&1 | tail -1
done

# 全库趋势
".../python.exe" scripts/wiki-linkcheck.py scan 2>&1 | grep -E "断链|歧义"
```

`scan` 报出的断链/歧义含大量**误报**：脚本不剥离代码围栏与行内代码，语法教学页里的
`[[X]]`、`[[...]]`、目录树示意都会被计入。**必须看明细逐个判真伪**。

### 9. 提交与推送

```bash
git add -A -- . ':!file' ':!wiki/笔记/image-example-wiki-map-view.png.md'
git commit -F - <<'EOF'
feat: <中文一句话概述>
<分条列出新增 / 修正 / 验证结果>
EOF
GIT_SSH_COMMAND="ssh" git push origin main
GIT_SSH_COMMAND="ssh" git ls-remote origin main   # 核实远端
```

**关键坑**：直接 `git push` 会报 `Could not read from remote repository`，
但 `ssh -T git@github.com` 认证正常 —— **必须加 `GIT_SSH_COMMAND="ssh"`**。

固定排除项：`file/`、`wiki/笔记/image-example-wiki-map-view.png.md`。

**提交前确认身份**（决定贡献图是否点亮）：

```bash
git config --show-origin --get-regexp '^user\.'   # local 应覆盖 global 的脏值
```

### 10. 收尾

- 删除 `.tmp_ingest/`（抽取文本与临时脚本，不入库）。
- 追加 `.workbuddy/memory/YYYY-MM-DD.md`（append-only 工作日志）。
- 有长期价值的约定写入 `.workbuddy/memory/MEMORY.md`（原地更新）。
- 子代理交回后若又自行改动文件，提交前务必 `git status` 复核。

## 常见问题

| 现象 | 原因 | 处理 |
|------|------|------|
| 新增页面大量「断链」 | 链接写成 basename 缺 `wiki/` 前缀 | 跑 `--only links` 或补 `wiki/` 前缀 |
| 链接「歧义」 | `.raw/` 与 `wiki/` 存在同名文件 | 改 `[[wiki/完整路径\|别名]]`；源头加 `.raw/` 到 `userIgnoreFilters` |
| 跑完脚本链接退化成裸 basename | 老版本 `wiki_target()` 以 `wiki/` 为基准 | 已修（2026-12-02）；确认用的是当前版本 |
| `hot.md` 被整体覆盖 | 加了 `--write-hot` | 从 git 恢复；平时不要加该开关 |
| `log.md` frontmatter 跑到文件中部 | 老版本 `append_log()` 拼在文件最前 | 已修；如见历史损坏，手工置顶 |
| 写出的 md 出现 `related:/n` | heredoc 内联 Python 的反斜杠被改写 | 含反斜杠的脚本用 Write 落成 `.py` 再执行 |
| push 报 Could not read from remote | git 调用的 ssh 未生效 | 加 `GIT_SSH_COMMAND="ssh"` |
| 子代理页面被重复改写 | 交付后仍在跑 | 发消息明确「停止编辑」；提交前复核 git status |
