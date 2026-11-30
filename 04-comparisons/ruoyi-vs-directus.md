---
type: comparison
status: draft
projects:
  - zhijiantianya/ruoyi-vue-pro
  - directus/directus
created: 2026-09-30
updated: 2026-09-30
---

# RuoYi/Yudao vs Directus

## 结论

- 首选：看目标决定，不存在“哪个一定更好”。
- 如果目标是“做企业后台 / 中台 / 真实业务系统”，优先学习 [[zhijiantianya--ruoyi-vue-pro]]。
- 如果目标是“把现有数据库快速变成后台 + API + 权限平台”，优先学习 [[directus--directus]]。
- 不建议：把它们简单当成相同类型的软件。它们解决的是两类不同的核心问题。

## 背景

这个比较的核心目的，不是探讨谁更流行，而是判断两类系统各自擅长什么：

- RuoYi / Yudao 更像“企业后台工程样本”，偏业务中台、权限、代码生成、多模块组织。
- Directus 更像“平台型后台能力层”，偏数据库驱动、元数据、API、Admin App 和自托管平台。

如果想做工程判断，最重要的不是名单，而是看它们分别的价值在什么位置：

- 业务系统：结构清晰、业务闭环完整、组织权限复杂
- 平台系统：快速落地后台、API 自动生成、数据结构驱动平台能力

## 项目列表

| 项目 | GitHub | 定位 | 技术栈 | License |
| --- | --- | --- | --- | --- |
| RuoYi / Yudao | `zhijiantianya/ruoyi-vue-pro` | 企业后台 / 业务中台 / SaaS 平台样本 | Java / Spring Boot / MyBatis Plus / Vue | MIT |
| Directus | `directus/directus` | Data-first admin platform / Headless CMS / API 平台 | TypeScript / Node.js / Vue | MSCL-1.0-GPL |

## 关键维度

| 维度 | RuoYi / Yudao | Directus | 判断 |
| --- | --- | --- | --- |
| 学习价值 | 非常强，适合学习企业后台工程结构和真实业务中台 | 很强，适合学习 metadata / API / admin app / platform design | 两者都高，但侧重点不同 |
| 业务贴合度 | 极强，贴近真实企业业务和系统管理能力 | 中等，偏标准后台和数据管理场景 | RuoYi 更适合真实业务系统 |
| 架构清晰度 | 结构很清晰，工程边界明显 | 架构也清晰，但重点更在平台和元数据机制 | 两者都不错 |
| 二次开发成本 | 配置与代码生成提高效率，但业务复杂度仍然高 | 低门槛快速落地后台，但平台能力边界要提前定义 | Directus 更快落地，RuoYi 更适合深度定制 |
| 部署复杂度 | 较高，通常需要 Java / MySQL / 前端 / 权限与业务模块共同配合 | 也不低，但更像平台型自托管服务 | 两者都不低 |
| 生态活跃度 | 强，国内企业后台生态很成熟 | 强，TypeScript / API / Headless CMS 路线生态优秀 | 生态都强 |
| License 风险 | MIT，较宽松 | MSCL-1.0-GPL，需单独评估 | RuoYi 更适合自由二开和商业落地 |

## 关键差异

### 1. 核心输入不同

RuoYi / Yudao：

- 以功能模块、权限、业务对象和代码生成为核心输入。
- 更像“用工程方式构建企业系统”。

Directus：

- 以数据库 schema、collection、field、metadata 为核心输入。
- 更像“用元数据驱动后台平台”。

### 2. 适合的目标不同

RuoYi / Yudao 更适合：

- 企业后台系统设计
- 中后台平台化
- 真实业务闭环
- 模块租户和系统权限建模

Directus 更适合：

- 数据库优先后台
- 内容管理 / 业务配置 / 内部平台
- API 与 Admin App 一体化
- 快速做管理后台和 CRUD 平台

### 3. 代码工程方式不同

RuoYi / Yudao：

- 体现的是业务中台、多模块、服务化、实体领域模型。
- 更接近传统企业系统工程实践。

Directus：

- 体现的是平台型设计、schema 反射、动态 CRUD、metadata API。
- 更接近产品平台和通用后台能力抽象。

## 证据

- 项目主卡：[[zhijiantianya--ruoyi-vue-pro]]、[[directus--directus]]
- 相关模式：
  - [[03-patterns/architecture/metadata-driven-admin-platform]]
  - [[03-patterns/access-control/rbac-with-data-scope]]
  - [[03-patterns/architecture/plugin-extension-boundary]]
- 相关阅读入口：
  - [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/README]]
  - [[02-reading-notes/directus--directus/README]]

## 最实用的判断方式

如果你要做“后台管理系统”的工程研究：

- 读 RuoYi / Yudao，理解企业后台如何组织

如果你要做“平台型后台 / 数据库驱动后台”的设计研究：

- 读 Directus，理解 metadata-driven admin platform 的架构

## 后续动作

- [ ] 把这份对比转成更短的结论卡，便于快速索引
- [ ] 补充一个“RuoYi/Yudao vs ERPNext”的对比，形成业务系统视角
- [ ] 补充一个“Directus vs Payload”的对比，形成数据库优先平台视角
