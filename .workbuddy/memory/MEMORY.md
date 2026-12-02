# 项目长期记忆 — claude-obsidian vault

## Vault 概况
- 根目录：D:\AI\Hermes\claude-obsidian，既是 Obsidian vault，也是 claude-obsidian 插件项目。
- 结构遵循 LLM Wiki 模式：`.raw/`（源文档，只读不可改）+ `wiki/`（生成的笔记）+ `_templates/`。
- CLAUDE.md 约定：每次回复开头必须称用户为"主人"；回答优先简体中文。
- **知识分层（2026-12-02 起成型）**：长笔记页（`AI相关学习资料/` 等，答"怎么做"）→ 实体页 `wiki/实体/`（答"谁/哪个产品"）→ 概念页 `wiki/概念/`（答"是什么/为什么"）→ 索引页。实体/概念页统一 `status: seed`，**只做定义与索引，深度内容外链长页、不复述**。
- 建页判断标准：同一实体/术语在 ≥2 个页面出现且每次都要额外解释时，才值得单独建页；否则留在长页里。

## Vault 根目录与链接语法（关键，已实测）
- vault 根 = 项目根（`.obsidian/` 与 `.vault-meta/transport.json` 均在根，`vault_root=/d/AI/Hermes/claude-obsidian`）。
- 因此 `wiki/` 下文件的 vault 路径必须带 `wiki/` 前缀：`[[wiki/语雀/ai-basics/X]]` 才能解析；写成 `[[语雀/ai-basics/X]]`（缺前缀）= 断链。
- `.obsidian/app.json` 的 `userIgnoreFilters` **未排除 `.raw/`**；`.raw/yuque/` 与 `wiki/语雀/` 大量同名 → basename `[[X]]` 有歧义。
- **结论：本库所有链接统一用 `[[wiki/完整路径|别名]]` 形式**，不依赖 basename 唯一性。

## 摄入流程约定（raw → wiki）
- 图片复制到 `_attachments/images/<分类>/`（镜像源目录结构），页面用相对路径 `../../_attachments/images/...` 引用。
- ⚠️ `_attachments/` 被 `.gitignore` 第 117 行排除 → **图片仅本地可见**；源图随 `.raw/` 正常入库。
- 每次摄入需更新：目标目录 `index.md`、`wiki/index.md`、`wiki/hot.md`、`wiki/log.md`、`.raw/.manifest.json`。

## 脚本与托管段落（重要限制）
- `scripts/check_raw_updates.py`：raw↔wiki 同步检查（非 yuque 文件走同路径映射）。`有待更新` 应为 0。
- `scripts/wiki-linkcheck.py`：`scan` 全库 / `file <相对路径>` 单文件。输出末行为「解析成功 N / 断链 N / 歧义 N」。
- ✅ **`scripts/rebuild_wiki_links.py` 已于 2026-12-02 修好，可整跑**（旧禁令解除）。修了 5 处根因：`wiki_target()` 改以 vault 根为基准（产 `wiki/…`）、`link_for()` 恒输出 `[[wiki/完整路径|别名]]`、`append_log()` 插到 `# 知识库日志` 之后（不再把 frontmatter 挤到中段）、存在性判断 `WIKI/`→`ROOT/`、`update_hot()` 默认不覆盖 `hot.md`（需 `--write-hot`）。新增 `normalize_basename_links()` 与 `--only links,catalog,related,graph,canvas,log,dashboard,lint` 分步开关。
- **`userIgnoreFilters` 与 `wiki-linkcheck.py` 互不相关**：前者只影响 Obsidian 自身解析（已把 `.raw/` 加入），后者独立遍历文件系统、不读 app.json。要降脚本报数只能改链接写法（`--only links` 归一化）。
- **Bash heredoc 内联 Python 会吃掉反斜杠**（`\n`→`/n`、`\s`→`/s`）：曾写出 `related:/n` 畸形行、让 `^source:\s*` 正则静默不匹配并误判 schema。含反斜杠的脚本一律先 Write 成 `.py` 再执行。
- **`relation_reason()` 的判定顺序决定关联段信息量**：原实现优先用共享 topic，而 `TOPIC_KEYWORDS` 里「AI」几乎命中一切页面 → 全库清一色「AI测试主题关联」。现按「特征标签（排除 概念/实体/AI 等泛化标签）> 同目录 > 非泛化 topic > 兜底」排序，原因才可区分（实测分布：标签关联 309 / 同目录 273 / Claude Code 201 …）。
- **`sources:` 只写 `.raw/` 纯字符串**：子代理常误写成 `wiki/...`。归一化四级解析：该页自身 `source:` → 同路径孪生 → `.md` 回退 `.html` → **语雀在磁盘上是 `.raw/yuque/`（不是 `.raw/语雀/`）**。
- **子代理交付后可能继续自改文件**：写入完成≠停止，提交前必须 `git status` 复核；发现被动过的页面立即发消息制止并校验 frontmatter 是否被删字段。
- **并发提交风险**：团队成员/子代理会自行 `commit` + `push`（提交作者与主控同为 `buer2233`，看 log 才分辨得出）；本会话出现过 2 次——`d63bfc9` 重复写日志条目、`733e507` 自作主张修脚本。**收尾必须 `git log --oneline -5` + `git status` 复核**，不要假设只有自己在提交，也不要假设自己写的日志还在。

## 数据质量
- 2026-08-13 扫描：全库断链 68 / basename 歧义 72（去重）。已修复 `wiki/语雀/关联分析.md`（eb5cc77）。
- 2026-09-10：新增 11 页 + 4 个索引更新，检查结果断链 0、歧义 0。
- **2026-12-02 大治理：断链 81 → 19、歧义 73 → 7**。手段 = `.raw/` 加入 `userIgnoreFilters` + `--only links` 归一化 105 文件 + `--only catalog` 重建索引 + 手工修 overview/个人档案/lint-report 共 9 处。
- **残留 19 死链 / 7 歧义基本都是误报**：检查器不剥离代码围栏与行内代码，语法教学页的 `[[X]]`、`[[...]]`、目录树示意、`.raw` 自身文件都会被计入。**看数字前先看明细**。
- **写日志/热缓存时不要出现完整的双括号链接**：写在反引号里也会被计入断链（已踩三次）。示例一律改成纯文字描述。
- ⚠️ `write_dashboard()` 与 `write_lint_report()` 曾硬编码 8 条缺 `wiki/` 前缀的链接（`index`、`语雀/index`、`元数据/dashboard` 等），每次生成注入 6 条断链；2026-12-02 已修，改脚本后再生成要复查 scan 数字。
- `.obsidian/graph.json` 每次提交都带 `scale` 浮点噪声 diff，无实际意义；但 `colorGroups` 变更（配色）是有效改动，不要顺手丢弃。

## 概念层 / 实体层（2026-12-02 建立）
- `wiki/实体/` 16 页（组织 4 / 人物 2 / 产品 8 / 工具 2），`wiki/概念/` 17 页（原理 6 / 生成控制 2 / 检索 2 / Agent 协议 3 / 评测 3 / 元概念 1）。
- 实体页 frontmatter：`entity_type`(person/organization/product/tool) + `role` + `first_mentioned`；概念页：`status: seed`。
- 正文范式：`**一句话结论**` → `定义` → `原理` → `常见误区` → `在本库中的位置` → `关联`；**深度内容只外链长页，不在概念页复述**。
- `sources:` 只放 `.raw/...` 纯字符串（子代理常误写 `wiki/...`，需归一化）。

## Git 环境
- 远端 origin = git@github.com:buer2233/buer-obsidian-wiki.git，分支 main。
- ⚠️ **推送必须加 `GIT_SSH_COMMAND="ssh"`**：直接 `git push` 会报 `Could not read from remote repository`，但 `ssh -T git@github.com` 认证正常（22/443 均可）。
- 提交排除项（沿用既有规则）：`wiki/笔记/image-example-wiki-map-view.png.md`。⚠️ 注意：`file/` 实际**未被** .gitignore 排除，`file/digital-curator-card.html` 处于 git 跟踪中（提交 c12cd5d）。
- 本机怪象：`refs/remotes/origin/` 引用无法持久化，`git status` 显示 `[gone]`；纯展示性问题，用 `git ls-remote origin main` 核实远端真实状态。
- ⚠️ **本机全局 Git 身份是脏的**：global（`C:/Users/admin/.gitconfig`）= `邓万鹏 / dengwanpeng`，`user.email` 不是合法邮箱 → GitHub 匹配不上账号、提交不计入贡献。本仓库已用 **local 层**覆盖为 `buer2233 / buer2233@users.noreply.github.com`（正确）。**任何新建仓库都要先 `git config user.email`**，否则推送成功但贡献图不亮。排查用 `git config --show-origin --get-regexp '^user\.'`。详见 `wiki/Codex/工程经验/Git提交身份与GitHub贡献图.md`。

## GitHub Pages 展示页（2026-09-10 已上线，实测）
- 仓库 `buer2233/buer-obsidian-wiki` 为 **public**，`has_pages=true`，Pages 源 = main 分支 `/docs`。
- 展示页文件：`docs/index.html`（内容同 `file/digital-curator-card.html`，标题「邓万鹏 · 数字生活策展人」）+ `docs/.nojekyll`；提交 7d294c8「新增GitHub展示页」，已推送远端。
- 线上地址 https://buer2233.github.io/buer-obsidian-wiki/ ，实测 HTTP 200、标题正确。
- 仓库 About → Website 已填该地址（GitHub API `homepage` 字段确认）。
- **费用结论**：public 仓库的 GitHub Pages **永久免费**，无时间限制、无需信用卡、无用量强制升级。仅当仓库转 **private** 才需 GitHub Pro $4/月。
- 免费软限制：站点 ≤1GB、带宽 100GB/月、构建 10 次/小时、不支持服务端代码（PHP/Python/Node 后端）、禁用于电商交易类站点。
- Pages 设置页的 **Visibility（GitHub Enterprise）** 是「站点私有化、仅企业成员 SSO 可见」开关，需 Enterprise Cloud $21/用户/月，本仓库需求用不到。
