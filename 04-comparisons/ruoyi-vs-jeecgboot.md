---
type: comparison
status: draft
projects:
  - zhijiantianya/ruoyi-vue-pro
  - jeecgboot/JeecgBoot
created: 2026-09-30
updated: 2026-09-30
---

# RuoYi/Yudao vs JeecgBoot

## 结论

- 首选：看重心不同。
- 如果你更想理解“企业后台工程结构、权限设计和业务中台扩展”，优先看 [[zhijiantianya--ruoyi-vue-pro]]。
- 如果你更想理解“低代码平台、在线表单、代码生成、流程与 AI 辅助”，优先看 [[jeecgboot--JeecgBoot]]。
- 不建议把它们简单当成“同一类后台模板”。它们的关键能力重心不同。

## 背景

这两者都属于国内 Java 后台系统与平台的代表，但它们解决的问题并不相同：

- RuoYi/Yudao 更偏工程化、模块化和真实业务中台。
- JeecgBoot 更偏低代码平台和在线配置能力。

如果你想看“后台系统如何从业务脚手架升级到平台能力”，这两个项目放在一起对照最适合。

## 项目列表

| 项目 | GitHub | 定位 | 技术栈 | License |
| --- | --- | --- | --- | --- |
| RuoYi / Yudao | `zhijiantianya/ruoyi-vue-pro` | 企业后台 / 业务中台 / SaaS 平台样本 | Java / Spring Boot / MyBatis Plus / Vue | MIT |
| JeecgBoot | `jeecgboot/JeecgBoot` | Java 低代码 / 零代码 / AI 后台平台 | Java / Spring Boot / Vue3 / Ant Design Vue | Apache-2.0 |

## 关键维度

| 维度 | RuoYi / Yudao | JeecgBoot | 判断 |
| --- | --- | --- | --- |
| 学习价值 | 强，适合理解工程化后台 | 强，适合理解低代码平台能力 | 两者都强，但主线不同 |
| 重心 | 权限、模块、代码生成、业务中台 | 在线表单、流程、报表、AI、低代码 | JeecgBoot 更平台化 |
| 适合做什么 | 企业后台和真实业务系统 | 低代码和业务建模平台 | 不同目标 |
| 二次开发方式 | 代码扩展 + 模块组合 | 配置驱动 + 代码生成 + 在线设计 | JeecgBoot 更偏生产力工具 |
| 架构复杂度 | 工程结构明显，模块边界重要 | 平台能力更强，但复杂度更高 | JeecgBoot 更容易“平台化过头” |
| 适合学习路线 | 中后台工程、权限、菜单、数据权限 | 低代码、表单、流程、报表、AI Skills | 看要学的能力决定 |

## 核心差异

### 1. RuoYi/Yudao 更偏“工程底座”

它的重点在：

- 模块拆分
- RBAC 和数据权限
- 菜单路由
- 代码生成
- 后端和前端协同组织

它更像“企业后台工程的骨架”。

### 2. JeecgBoot 更偏“平台化能力”

它的重点在：

- 在线表单设计
- 低代码/零代码方案
- 工作流与报表
- AI Skills / MCP / AI Flow
- 配置驱动开发与生成式开发

它更像“把后台能力产品化为平台”。

### 3. 如果你只看表面，容易误判

很多人会觉得它们都属于“后台模板”，其实它们的差异非常明显：

- RuoYi/Yudao 更像“可扩展的后台工程样本”
- JeecgBoot 更像“可配置的后台平台样本”

这会直接影响你后续是否要学：

- 权限和工程边界？
- 低代码和流程设计？
- AI 集成和平台扩展？

## 证据

- 项目主卡：[[zhijiantianya--ruoyi-vue-pro]]、[[jeecgboot--JeecgBoot]]
- 相关模式：
  - [[03-patterns/access-control/rbac-with-data-scope]]
  - [[03-patterns/workflow/workflow-approval-pattern]]
  - [[03-patterns/architecture/plugin-extension-boundary]]
- 相关阅读入口：
  - [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/README]]
  - [[02-reading-notes/jeecgboot--JeecgBoot/README]]

## 最实用的判断方式

如果你要理解：

- 如何做企业后台工程

看 RuoYi/Yudao。

如果你要理解：

- 如何把后台能力做成低代码平台

看 JeecgBoot。

## 后续动作

- [ ] 做一版更短的结论卡，方便快速索引
- [ ] 补一版 “JeecgBoot vs ERPNext” 对比，比较低代码平台与 ERP 套件
- [ ] 给后台脚手架路线补一个统一的学习路线图
