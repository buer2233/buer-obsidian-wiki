---
type: entity
title: "JaCoCo"
created: 2026-12-02
updated: 2026-12-02
entity_type: tool
role: "Java 代码覆盖率统计工具"
first_mentioned: "[[wiki/测试开发相关学习资料/JaCoCo代码覆盖率工具从入门到工程落地|JaCoCo 代码覆盖率工具：从入门到工程落地]]"
tags:
  - 实体
  - 产品
status: seed
related:
  - "[[wiki/测试开发相关学习资料/JaCoCo代码覆盖率工具从入门到工程落地|JaCoCo 代码覆盖率工具]]"
  - "[[wiki/软件测试学习资料/05_接口自动化必背学习资料|接口自动化必背]]"
  - "[[wiki/测试开发相关学习资料/index|测试开发相关学习资料索引]]"
sources:
  - ".raw/测试开发相关学习资料/JaCoCo代码覆盖率工具从入门到工程落地.md"
---

# JaCoCo

**一句话结论：JaCoCo（Java Code Coverage）是开源 Java 代码覆盖率工具，用运行时探针记录哪些指令、分支、行被测试执行到，并输出可视化报告与 CI 门禁依据。**

## 是什么

它在测试运行的同时「偷偷记录」代码执行轨迹：通过**插桩（Instrumentation）**把探针注入 Java 字节码，执行流经过时把探针对应的 `boolean` 置为 `true`，结束后写出 `.exec` 执行数据，再结合源码与 class 生成覆盖率报告。

对测试同学而言，它之于 Java 等价于 `coverage.py` / `pytest-cov` 之于 Python，只是维度更细、与 JVM 结合更深。本库的落地指向是把它当「接口自动化的覆盖度量仪表盘」——用例跑完后，一眼看出哪些 Controller / Service / DAO 分支没被触达，再反哺补测。

必须讲清边界：覆盖率 ≠ 质量。100% 覆盖不代表断言有效（一行 `assertTrue(true)` 就能「执行」很多代码），它也不验证业务正确性、不能替代测试设计。

## 关键事实

| 项目 | 内容 |
|---|---|
| 生态 | **Java**（JVM 字节码插桩），常用于 Maven / Gradle / TestNG / Ant |
| 常用版本 | `org.jacoco:jacoco-maven-plugin` **0.8.12**（源文示例版本） |
| 三种插桩模式 | On-the-fly（`-javaagent`，类加载时注入，Maven 默认）/ Offline（预改写 `.class`，用于 Android、OSGi）/ Server-Client（agent 开 TCP 端口，`dump` 拉取远程数据） |
| 五个覆盖维度 | 指令 Instructions / 分支 Branches / 行 Lines / 类 Classes / 方法 Methods |
| 报告格式 | **HTML**（可视化最常用）/ **XML**（供 CI 解析、结构化程度最高）/ **CSV**（脚本处理） |
| 执行数据 | `target/jacoco.exec`；多份可 `merge` 合并，多模块用 `report-aggregate` 汇总 |
| CI 门禁 | `check` goal + `rules`（counter + COVEREDRATIO + minimum），不达标即构建失败 |
| 起步阈值建议 | 指令 ≥80%、分支 ≥60%、行 ≥80%、类/方法 ≥90% |

## 在本库中的位置

- **接口自动化度量**：测试进程与被测 Java 服务通常不在同一 JVM，方案一是 `@SpringBootTest` 同进程，方案二是让服务以 agent **tcpserver** 模式启动、测试结束后 `dump` 采集，适配 SIT/预发环境。
- **门禁工程化**：只卡总包 + 关键包，排除 `@Data`、getter/setter、常量类、POJO；存量代码难达标时改用**增量覆盖率**（Git diff），避免「为凑数字写无效测试」。
- **AI 补测闭环**：把 JaCoCo **XML** 报告 + 源码喂给 AI，识别高价值未覆盖方法、生成补测用例骨架，人工确认后回填，形成「跑测 → 找盲点 → 补测」闭环。

插桩原理、完整 Maven 配置、微服务聚合与远程采集步骤见主笔记，本页不复述。

## 关联

- [[wiki/测试开发相关学习资料/JaCoCo代码覆盖率工具从入门到工程落地|JaCoCo 代码覆盖率工具：从入门到工程落地]] — 三阶段完整教程：原理、Maven 实践、工程落地
- [[wiki/软件测试学习资料/05_接口自动化必背学习资料|接口自动化必背]] — 接口自动化体系，JaCoCo 是其覆盖度量的补充维度
- [[wiki/测试开发相关学习资料/Flask-DRF与Java后端框架对照学习|Flask-DRF 与 Java 后端框架对照学习]] — 理解被测 Java 服务结构的前置背景
- [[wiki/测试开发相关学习资料/index|测试开发相关学习资料索引]] — 本目录全部笔记入口

## 🔗 自动关联索引

<!-- AUTO-LINK-INDEX:START -->
- [[wiki/实体/Langfuse|Langfuse]] — 标签关联：产品
- [[wiki/实体/Playwright|Playwright]] — 标签关联：产品
- [[wiki/实体/browser-use|browser-use]] — 标签关联：产品
- [[wiki/测试开发相关学习资料/Flask-DRF与Java后端框架对照学习|Flask-DRF与Java后端框架对照学习]] — UI自动化主题关联
- [[wiki/测试开发相关学习资料/JaCoCo代码覆盖率工具从入门到工程落地|JaCoCo代码覆盖率工具从入门到工程落地]] — 接口自动化主题关联
- [[wiki/软件测试学习资料/05_接口自动化必背学习资料|05_接口自动化必背学习资料]] — UI自动化主题关联
- [[wiki/实体/Faiss|Faiss]] — 标签关联：产品
- [[wiki/实体/Jev|Jev]] — 标签关联：产品
<!-- AUTO-LINK-INDEX:END -->
