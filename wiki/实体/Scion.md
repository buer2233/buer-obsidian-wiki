---
type: entity
title: "Scion"
created: 2026-12-02
updated: 2026-12-02
entity_type: product
role: "Anthropic 自研的源代码控制系统，替代 git 的客户端侧假设"
first_mentioned: "[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计]]"
tags:
  - 实体
  - 产品
  - 版本控制
status: seed
related:
  - "[[wiki/实体/Anthropic|Anthropic]]"
  - "[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic 源代码控制系统重设计]]"
  - "[[wiki/概念/代码覆盖率类型|代码覆盖率类型]]"
sources:
  - ".raw/AI相关学习资料/Anthropic源代码控制系统重设计.md"
---

# Scion

**一句话结论：Scion 是 Anthropic 为「AI 让代码合并量 4 个月涨 10 倍」这一新现实重造的源代码控制系统——它把 git「客户端可以离线、所以历史必须完整复制到本地」的假设换成「客户端永远在线、元数据放数据库」，换来检出快两个数量级、基础设施资源占用缩小约 200 倍。**

## 是什么

一套**自研的版本控制系统 + 代码审查系统**（Scion + Antique），用于替代 git 在超高频合并场景下的性能瓶颈。核心改动是**不肯再让每个客户端持有完整历史**：changeset 元数据存 Spanner，文件内容存云对象存储（内容寻址、压缩、去重），tree 等派生结构由服务端按需生成。

## 关键事实

| 项目 | 内容 |
|---|---|
| 出品方 | Anthropic（工程博客 2026-10-13） |
| 触发条件 | AI 编码使合并量 **4 个月涨 10 倍**，git 成为瓶颈 |
| 核心前提反转 | 从「客户端可离线」改为「**客户端永远在线**」 |
| 存储分层 | changeset 元数据 → Spanner；文件内容 → 云存储（内容寻址）；tree → 服务端派生 |
| ref 操作 | 移动 ref 只是一次 **Spanner 单行 CAS**，与创建 changeset 解耦 |
| 收益 | 检出快两个数量级；基础设施资源占用缩小约 200 倍 |

## 设计与 git 的根本差异

| 维度 | git | Scion |
|---|---|---|
| 历史存放 | 每个 clone 持有完整历史 | 元数据在数据库、blob 在对象存储，客户端不持有全量 |
| 提交单位 | commit（含完整 tree 快照） | **changeset**（只存相对第一个父提交的变更文件列表 + 内容寻址指针） |
| 离线性 | 强假设：可离线操作 | 明确放弃：假设始终在线 |
| tree 结构 | 提交内固化 | **不存储**，由服务端从 file_changes 派生 |

## 在本库中的位置

- 完整论证（瓶颈转移、三级缓存、检出流程、Antique 审查）：[[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic 源代码控制系统重设计]]
- 它是「**假设决定设计**」这一判断的最佳实例——不是 git 写得不好，是 git 服务的时代变了

## 关联

- [[wiki/实体/Anthropic|Anthropic]] — 出品方
- [[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic 源代码控制系统重设计]] — 设计取舍与实测数据的出处
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering]] — 同为「范式换根」的工程案例

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Anthropic|Anthropic]] — 同目录知识群
- [[wiki/AI相关学习资料/Graph Engineering从概念到测试落地|Graph Engineering从概念到测试落地]] — 性能测试主题关联
- [[wiki/AI相关学习资料/Anthropic源代码控制系统重设计|Anthropic源代码控制系统重设计]] — 标签关联：版本控制
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/DeepSeek|DeepSeek]] — 同目录知识群
- [[wiki/实体/Claude Code|Claude Code]] — 标签关联：产品
- [[wiki/实体/Codex|Codex]] — 标签关联：产品
- [[wiki/实体/JaCoCo|JaCoCo]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
