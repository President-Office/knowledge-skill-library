# Knowledge Skill Library

这个知识库用于系统学习 GitHub 上的开源项目，并把阅读源码、运行实践、架构判断和可复用经验沉淀下来。

它不是聊天记录归档，也不是某个项目的临时进度看板。这里保存的是经过整理后能长期复用的知识：一个项目为什么值得学、源码怎么读、架构如何拆、和同类项目相比差异是什么、以后遇到类似问题可以复用什么方法。

## 快速入口

- [[Home]]
- [[00-inbox/README]]：临时收集入口，先放链接、想法和待整理资料。
- [[01-projects/README]]：每个开源项目一张主卡，记录定位、学习目标、仓库结构、关键模块和结论。
- [[02-reading-notes/README]]：源码阅读笔记，按模块、调用链、PR、Issue 或功能点拆分。
- [[03-patterns/README]]：从项目中抽出的通用工程模式、架构模式、代码组织方式。
- [[04-comparisons/README]]：同类项目横向对比，用于技术选型和判断优先级。
- [[05-practice-labs/README]]：本地运行、改造实验、最小复现和二次开发记录。
- [[06-glossary/README]]：术语、概念、缩写、项目内黑话。
- [[github-project-intake]]
- [[weekly-open-source-learning]]

## 学习一个开源项目的流程

1. 在 [[00-inbox/README]] 放入 GitHub 链接和初步动机。
2. 用 `01-projects/_template-open-source-project.md` 建立项目主卡。
3. 先读 `README`、官方文档、目录结构、启动方式和核心配置。
4. 在 [[02-reading-notes/README]] 记录关键模块的源码阅读过程。
5. 在 [[05-practice-labs/README]] 记录本地运行、调试、改造和验证结果。
6. 把可迁移的做法提炼到 [[03-patterns/README]]。
7. 如果涉及选型，把项目放进 [[04-comparisons/README]] 和同类项目比较。
8. 更新相关 README 索引，保证以后能快速找回。

## 宏观工程认知框架

这个知识库的核心，不是把每个项目读到源码细节，而是建立“怎么看懂一个计算机系统”的方法论。真正重要的是：

- 这个系统解决什么问题？
- 它属于哪一类工程：后台、平台、ERP、CMS、脚手架、低代码、SaaS？
- 它的核心约束是什么：权限、多租户、数据一致性、扩展性、部署复杂度？
- 它的核心设计范式是什么：代码驱动、元数据驱动、平台化、插件化、状态机？
- 它的优点、代价和适用场景分别是什么？
- 什么时候能复用，什么时候不能盲目复制？

工程知识的价值，不在于“我记住了某个函数”，而在于“我能判断一个系统为什么会这样设计，以及它是否适合我的场景”。

## 学习路线地图

建议按能力路线学习，而不是只按仓库名随机打开。

### 路线 A：企业后台 / 业务系统

适合：想建立后台权限、业务模块、表单、代码生成、菜单路由等工程认知。

优先路径：

- [[zhijiantianya--ruoyi-vue-pro]]：企业后台和业务中台的常见实践。
- [[zhijiantianya--yudao-cloud]]：微服务、网关、配置、治理和分布式组件。
- [[frappe--erpnext]]：ERP 和 DocType 业务模型的完整闭环。
- [[jeecgboot--JeecgBoot]]：低代码 / 零代码 / 工作流 / 在线表单方向。

### 路线 B：数据库优先平台 / Headless CMS / API 平台

适合：想理解“数据库元数据如何驱动后台、API 和权限”这一类平台架构。

优先路径：

- [[directus--directus]]：数据库优先后台和 API 平台，适合分析元数据驱动设计。
- [[payloadcms--payload]]：TypeScript + Next.js 全栈后台与 CMS 的组合方式。
- [[database-first-admin-platforms]]：同类产品的横向比较。

### 路线 C：后台前端底座 / 管理端工程化

适合：想理解前端管理端的路由、权限、布局、组件、状态、脚手架组织方式。

优先路径：

- [[yudaocode--yudao-ui-admin-vue3]]：单应用后台管理端。
- [[yudaocode--yudao-ui-admin-vben]]：基于 monorepo 的平台化前端工程。
- [[03-patterns/framework-characteristics/README]]：对各类后台框架的快速立体理解。

### 路线 D：Go / Java / TypeScript 生产级脚手架

适合：想理解不同技术栈下的规范化开发脚手架和应用结构。

优先路径：

- [[flipped-aurora--gin-vue-admin]]：Go 后端 + Vue 前端脚手架。
- [[zhijiantianya--ruoyi-vue-pro]]：Java 企业后台脚手架。
- [[directus--directus]]：TypeScript monorepo 工程样本。

## 这个知识库的四层结构

1. 项目层：主卡、项目定位、技术栈和学习目标。
2. 阅读层：源码阅读笔记，解释入口、调用链和关键设计。
3. 模式层：跨项目提炼出的复用能力，如权限、扩展、元数据、多租户等。
4. 选择层：对比、选型、风险、适用场景与坑点。

这个结构的目的，是把“我读了什么”转成“我学到了什么、什么时候能复用、哪些地方不能盲目套用”。

## Obsidian 约定

1. 内部链接统一使用 Obsidian wikilink，格式为“目录/文件名 + 显示名”。
2. 不使用 `../../` 形式的相对路径。
3. 索引页优先链接到 `README`，项目页优先链接到主卡。
4. 新项目、阅读笔记、对比文档都要同步更新索引。

## 写入原则

1. 结论优先：不要只摘抄资料，要写出自己的判断。
2. 证据清楚：重要结论标明来源，是源码、文档、Issue、运行结果还是推断。
3. 项目事实回项目卡：具体项目的结构、命令、模块放在 `01-projects/` 或 `02-reading-notes/`。
4. 可复用经验进模式库：跨项目有用的架构、代码和流程经验放进 `03-patterns/`。
5. 对比单独沉淀：选型、竞品、技术路线比较放进 `04-comparisons/`。
6. 敏感信息不入库：不保存 token、密码、客户隐私、服务器凭据和未授权资料。

## 推荐命名

项目主卡：

```text
01-projects/<owner>--<repo>.md
```

源码阅读笔记：

```text
02-reading-notes/<owner>--<repo>/<module-or-topic>.md
```

模式总结：

```text
03-patterns/<domain>/<pattern-name>.md
```

对比文档：

```text
04-comparisons/<topic>-comparison.md
```

实践记录：

```text
05-practice-labs/<owner>--<repo>/<experiment>.md
```

## 当前任务

- 先把这个库建设成开源项目学习的稳定容器。
- 每次选择一个 GitHub 项目，按模板建立项目卡。
- 学完一个模块后，至少沉淀一条源码阅读笔记或模式总结。
