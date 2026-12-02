# Codex工程经验

> 使用Codex/Claude Code过程中积累的工程经验和问题解决方案

---

## 📚 文档列表

- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows路径解析错误规避]] — **Git SSH 配置**：Windows 路径解析问题、正斜杠解决方案（推送「连不上」时先看）
- [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git提交身份与GitHub贡献图]] — **Git 身份 / GitHub 贡献**：身份三层、`--reset-author`、邮箱验证、私有仓库贡献开关（推送成功但不归属时看）

---

## 🔗 关联关系

```
工程经验
    ├── Git SSH Windows路径解析错误规避   ← 推送「连不上」
    │       ├── Docker（容器化部署经验）
    │       └── Jenkins全攻略（CI/CD配置经验）
    └── Git提交身份与GitHub贡献图          ← 推送「连上了但不归属」
            └── 实战记录：用Obsidian+Claude Code解决Git推送问题
```

> 两篇是 Git 推送问题的**前后两段**：先解决链路（SSH 路径解析），再解决归属（提交邮箱 + GitHub 开关）。

---

## 🏷️ 关键概念

- **GIT_SSH_COMMAND：** Git SSH命令配置
- **Windows路径解析：** 反斜杠vs正斜杠问题
- **MSYS：** Git for Windows的运行时环境
- **`--show-origin`：** 查看某条 git config 实际来自哪个配置文件（system/global/local）
- **committer vs author：** 两者都参与 GitHub 归属判定，`--author` 只改前者之外的那一半

<!-- AUTO-CATALOG:START -->

## 自动页面目录

- [[wiki/Codex/工程经验/Git SSH Windows路径解析错误规避|Git SSH Windows路径解析错误规避]] — Git SSH Windows路径解析错误规避
- [[wiki/Codex/工程经验/Git提交身份与GitHub贡献图|Git提交身份与GitHub贡献图]] — Git 提交身份与 GitHub 贡献图

<!-- AUTO-CATALOG:END -->
