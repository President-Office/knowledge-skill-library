---
type: open-source-project
status: active
source: github
repo: directus/directus
homepage: https://github.com/directus/directus
license: MSCL-1.0-GPL
language: TypeScript / Vue
tags: [typescript, headless-cms, admin-panel, database-first, api, auth, sdk, vue]
created: 2026-06-30
updated: 2026-06-30
---

# directus/directus

## 一句话定位

Directus 是数据库优先的后台平台：把现有数据库变成 Headless CMS、Admin Panel、即时 API、权限系统和可定制应用界面。它适合学习“围绕数据库元数据自动生成后台和 API”的产品化架构。

## 为什么学它

- 它和 RuoYi / JeecgBoot / gin-vue-admin 不同，不是从代码生成 CRUD 出发，而是从数据库和元数据出发生成管理后台与 API。
- 它适合学习 Headless CMS、数据模型反射、权限、字段/集合配置、Admin App、SDK、扩展包和 API 层的组合方式。
- 它是 TypeScript monorepo，能补上当前知识库里 TS 后台平台方向。
- 它适合和后续 `Strapi`、`Payload`、`Supabase` 做“后台/CMS/API 平台”横向对比。

## 它真正的学习价值

Directus 的意义，不在于“它支持 CRUD”，而在于它把一个通用后台平台的几个关键能力压缩到了一个非常清晰的框架中：

### 1. 元数据驱动的后台设计

它不是通过手工编写页面和 API 来做后台，而是通过数据库结构和集合定义来驱动：

- collection 结构定义
- field 类型与 layout
- relation 和权限
- 自动生成的 API 和管理端

这使它非常适合研究“平台化后台如何从 schema 走向产品能力”。

### 2. API + Admin App + SDK 三层工作方式

Directus 很适合学习一种平台型组织方式：

- API 层承接真实数据访问
- Admin App 根据元数据动态组装界面
- SDK 对外暴露接口和认证能力

这是一种特别适合“业务平台化”的结构，和传统 MVC 程序的组织思路明显不同。

### 3. 扩展和平台性设计

它的学习价值不仅在 CRUD，还在扩展系统：

- custom interfaces
- custom layouts
- flows
- hooks
- extensions

这些能力让它看起来不像一个简单 CRUD 工具，而更像一个后台平台。

## 不该把它误解成什么

Directus 很容易被误解成“一个 CMS”，或者“一个数据库管理工具”，但它本质上是一个平台化的后台能力层：

- 它对数据模型非常敏感
- 它依赖 metadata 来驱动 UI 和权限
- 它擅长标准后台场景，但不一定适合所有高度定制的业务流程
- 它的价值在“快速把数据库变成后台”，而不是“把所有业务都变成数据库表”

如果你把它当成一个纯粹的 CMS，就会忽略它最重要的能力：它是如何让“数据库结构”成为应用逻辑的中央输入。

## 真实学习难点

Directus 最难的部分，不是看懂 API，而是理解它如何把数据模型、权限、界面和扩展系统串起来：

- collection 是如何被识别和反射的
- field 类型和 admin UI 如何绑定
- 权限和 item 层面的数据隔离如何实现
- sdk 与 api contract 如何保持一致
- database-first 设计在复杂业务中何时会失去灵活性

这也是它和传统 CRUD 项目的最大差别：它要求你把代码逻辑从“页面与接口”往“metadata 与 platform contract”转移。

## License 注意

Directus 的许可证是 `MSCL-1.0-GPL`，不是 MIT / Apache 这类宽松许可证。它适合学习源码和架构；如果要商用、托管成服务、分发或作为产品底座，必须单独评估许可证条款。

## 技术栈初判

| 层次 | 技术/概念 |
| --- | --- |
| 语言 | [[TypeScript]] |
| 管理端 | [[Vue]] / [[Vite]] |
| Monorepo | [[pnpm workspace]] |
| Node | [[Node.js]] |
| 包管理 | [[pnpm]] |
| 核心形态 | [[API]]、[[Admin App]]、[[CLI]]、[[SDK]]、[[Monorepo Package]] |
| 产品范式 | [[Database-first]]、[[headless-cms]]、[[Admin Panel]]、[[Instant API]] |

## 顶层目录入口

关键顶层结构：

```text
directus/
├── .changeset
├── .github
├── api
├── app
├── directus
├── packages
├── sdk
├── tests
├── Dockerfile
├── docker-compose.yml
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── readme.md
└── license
```

核心子目录：

```text
api/       # Directus API 服务包
app/       # 管理端应用
directus/  # CLI/主包入口
sdk/       # TypeScript SDK
packages/  # 共享包和扩展能力
tests/     # 测试
```

## 第一阶段阅读路线

### 1. 先读 monorepo 和运行入口

目标：搞清楚 Directus 的包边界、构建方式和服务启动入口。

优先阅读：

- `package.json`
- `pnpm-workspace.yaml`
- `directus/package.json`
- `api/package.json`
- `app/package.json`
- `sdk/package.json`

关联知识节点：

- [[02-reading-notes/directus--directus/monorepo-structure]]
- [[02-reading-notes/directus--directus/runtime-entrypoints]]
- [[monorepo]]
- [[Monorepo Package]]
- [[CLI]]

### 2. 再读数据库优先模型

目标：理解 Directus 如何从数据库 [[schema]] / [[Metadata]] 组织 collections、fields、relations、[[权限模型]] 和 [[API]]。

优先阅读：

- `api/src`
- `packages`
- 数据模型、schema、权限、迁移相关模块。

关联知识节点：

- [[02-reading-notes/directus--directus/database-first-model]]
- [[02-reading-notes/directus--directus/metadata-and-permissions]]
- [[Database-first]]
- [[Metadata]]
- [[schema]]
- [[权限模型]]

### 3. 读 [[Admin App]] 和 [[SDK]]

目标：理解管理端如何消费后端 [[API]]，[[SDK]] 如何把 [[API]] 封装给外部应用。

优先阅读：

- `app/src`
- `sdk/src`
- `api/src`

关联知识节点：

- [[02-reading-notes/directus--directus/admin-app-architecture]]
- [[02-reading-notes/directus--directus/sdk-and-api-contract]]
- [[Admin App]]
- [[API]]
- [[SDK]]
- [[Vue]]

### 4. 读扩展机制

目标：Directus 的学习价值不只在 CRUD，而在扩展包、hooks、flows、custom interfaces/layouts 等产品化扩展方式。

优先阅读：

- `packages`
- `api/src`
- `app/src`

关联知识节点：

- [[02-reading-notes/directus--directus/extension-system]]
- [[插件体系]]
- [[Monorepo Package]]
- [[API]]
- [[Admin App]]

## 核心问题清单

- [ ] Directus 的 monorepo 包之间如何依赖？
- [ ] [[CLI]] 如何启动 [[API]] 服务？
- [ ] 它如何发现和表达数据库 collections、fields、relations？
- [ ] 元数据表和真实业务表如何分离？
- [ ] 权限系统如何控制 collection、field、item 和 operation？
- [ ] [[Admin App]] 如何根据元数据动态渲染列表、表单和关系？
- [ ] [[SDK]] 如何抽象认证、请求、类型和资源操作？
- [ ] 扩展系统如何接入 [[API]] 和 [[Admin App]]？
- [ ] 它和 JeecgBoot 的“低代码/代码生成”相比，数据库优先模式的优势和代价是什么？
- [ ] `MSCL-1.0-GPL` 对自建服务、SaaS、二次分发分别有什么限制？

## 可沉淀模式

后续优先沉淀到 `03-patterns/` 的方向：

- 数据库优先后台平台架构。
- 元数据驱动 [[Admin App]]。
- Headless CMS 权限模型。
- [[API]] + [[Admin App]] + [[SDK]] 三件套组织方式。
- TypeScript monorepo 的包边界。
- 自托管后台平台的许可证风险评估。

## 当前判断

Directus 应该作为“数据库优先后台平台”的代表项目学习。它和当前已收项目的关系是：

- `ruoyi-vue-pro`：Java 企业后台和业务中台。
- `JeecgBoot`：Java 低代码/零代码/AI 辅助后台平台。
- `gin-vue-admin`：Go + Vue 后台脚手架。
- `ERPNext`：完整 ERP 和 Frappe 元数据业务系统。
- `Directus`：数据库优先的 Headless CMS / Admin / API 平台。

后续不要按普通 MVC CRUD 项目读 Directus，而要按 [[schema]] introspection、[[Metadata]]、[[权限模型]]、[[Admin App]]、[[SDK]] 和 extensions 这条线读。

## 相关笔记

- [[02-reading-notes/directus--directus/README]]
- [[05-practice-labs/directus--directus/local-setup]]
- [[database-first-admin-platforms]]
