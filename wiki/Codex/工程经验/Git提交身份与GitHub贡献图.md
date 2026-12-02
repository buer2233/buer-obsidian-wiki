---
type: reference
title: "Git 提交身份与 GitHub 贡献图"
source: ".raw/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md"
created: 2026-12-02
updated: 2026-12-02
tags:
  - git
  - github
  - 工程经验
  - 配置排查
related:
  - "[[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避]]"
  - "[[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录]]"
---

# Git 提交身份与 GitHub 贡献图

> **核心结论：`user.name` 只是显示名，`user.email` 才决定归属。
> 推送到远端 ≠ 计入贡献——中间隔着「邮箱验证」和「私有仓库开关」两道关。**

---

## 一、现象

`git push` 明确成功（`a2aed75..0ca9a60 master -> master`），但 GitHub 个人主页的 contributions 图一格不亮，提交记录里的头像也是灰色的。

排查身份：

```bash
git config --show-origin --get-regexp '^user\.'
# file:C:/Users/admin/.gitconfig	user.name 邓万鹏
# file:C:/Users/admin/.gitconfig	user.email dengwanpeng
```

`user.email` 是 `dengwanpeng`——**连合法邮箱格式都不是**。GitHub 用邮箱把提交匹配到账号，匹配不上就既不归属、也不计入贡献。

---

## 二、根因：Git 身份有「三层」，全局层会静默接管

| 层级 | 位置 | 生效范围 | 优先级 |
|---|---|---|---|
| system | `Git安装目录/etc/gitconfig` | 整台机器 | 最低 |
| **global** | `C:/Users/admin/.gitconfig` | 当前用户**所有仓库** | 中 |
| **local** | `<仓库>/.git/config` | **仅当前仓库** | **最高** |

关键点：

- 三层是**叠加**而非互斥，未设 local 时 global 静默生效——所以"我在别的仓库明明是对的"和"这个仓库就是不对"可以同时成立。
- 判断到底哪个文件在生效，靠 **`--show-origin`**，不要靠猜。
- 公司机器上 global 常被统一配置（真实姓名 + 内部邮箱），个人项目若不自设 local，提交会沿用公司身份。

---

## 三、修复：三件事一起做才算完

### ① 给仓库设本地身份（推荐）

不污染公司工作仓库，作用域最小：

```bash
cd "你的项目目录"
git config user.name  "buer2233"
git config user.email "dwanpeng@gmail.com"
```

### ② 改写已经产生的错误提交

```bash
git commit --amend --reset-author --no-edit
git push --force-with-lease origin main
```

要点辨析：

| 写法 | 效果 |
|---|---|
| `--reset-author` | **author 和 committer 一起**重置为当前配置 |
| `--author="..."` | 只改 author，**committer 仍是旧身份** |
| `--force-with-lease` | 先检查远端有无他人新提交，有则拒绝，防止冲掉别人的工作 |
| `--force` | 无条件覆盖，危险 |

改写会改变 SHA（作者信息参与哈希计算），所以**必须强制推送**；已发布的历史改写会影响协作者，团队仓库慎用。

### ③ GitHub 侧的两个开关（脚本改不了）

- **Settings → Emails**：把 `dwanpeng@gmail.com` 加入并**完成邮件验证**。未验证的邮箱不会被认可为贡献归属。
- **Contribution settings**：勾选 **"Include private contributions on my profile"**。
  私有仓库的提交**默认不计入**公开贡献图——这是"明明提交了却看不到"的最常见原因之一。

---

## 四、命令速查

```bash
# 查身份（含来源文件）
git config --show-origin --get-regexp '^user\.'

# 设本地身份
git config user.name  "buer2233"
git config user.email "dwanpeng@gmail.com"

# 改写最近一次提交的身份
git commit --amend --reset-author --no-edit

# 安全强制推送
git push --force-with-lease origin main
```

---

## 五、交付前自检

```bash
cd "你的项目目录"
git config --get user.name && git config --get user.email   # 身份对不对
git log -1 --format='%an <%ae>'                             # 提交里实际写的是什么
git status -sb | head -1                                    # 推上去了没
```

三条全过，才算"提交完成"；贡献图是否点亮还要确认 Email 已验证 + 私有仓库开关已开。

---

## 六、常见误区

| 误区 | 事实 |
|---|---|
| 改了 `user.name` 就等于改了归属 | 归属只看 `user.email`，`user.name` 仅显示 |
| 只加 `--author` 就够 | committer 仍是旧身份，GitHub 仍可能不归属 |
| `git push` 成功就是完成了 | 推送只是链路；归属还卡在邮箱验证与仓库可见性 |
| 私有仓库的提交自动算贡献 | 默认不算，需主动勾选 Include private contributions |
| 邮箱随便填个字符串也能认 | 必须是该 GitHub 账号下**已验证**的邮箱 |

---

## 🔗 关联文档

- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows 路径解析错误规避]] — 推送链路本身不通（`Could not read from remote repository`）时先看这篇
- [[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|用 Obsidian + Claude Code 解决 Git 推送问题的实战记录]] — 本篇的来源实战叙事
- [[wiki/index|知识库主索引]]

---

## 📎 源文件

- `.raw/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录.md`（2026-12-02 补充章节）

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows路径解析错误规避]] — 同目录知识群
- [[wiki/笔记/用Obsidian+Claude Code解决Git推送问题的实战记录|用Obsidian+Claude Code解决Git推送问题的实战记录]] — 标签关联：git
- [[wiki/实体/Claude Code|Claude Code]] — Claude Code主题关联
- [[wiki/实体/Codex|Codex]] — Claude Code主题关联
- [[wiki/AI相关学习资料/AI-Infra-Guard项目分析与Windows部署实践|AI-Infra-Guard项目分析与Windows部署实践]] — Claude Code主题关联
- [[wiki/AI相关学习资料/OWASP-LLM-Top10-2025与大模型安全测试|OWASP-LLM-Top10-2025与大模型安全测试]] — Claude Code主题关联
- [[wiki/AI相关学习资料/Pi源码精读顺序清单|Pi源码精读顺序清单]] — Claude Code主题关联
- [[wiki/个人信息/个人档案|个人档案]] — Claude Code主题关联
<!-- AUTO-LINK-INDEX:END -->
