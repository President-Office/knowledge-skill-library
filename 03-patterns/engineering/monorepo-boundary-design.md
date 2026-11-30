---
type: engineering-pattern
status: draft
sources:
  - directus/directus
  - payloadcms/payload
  - yudaocode/yudao-ui-admin-vben
tags: [monorepo, package-boundary, shared-packages, frontend-platform]
created: 2026-09-30
updated: 2026-09-30
---

# Monorepo 边界设计

## 解决什么问题

在多模块项目中，最容易出现的不是“写不出代码”，而是“模块之间边界不清，互相依赖越来越深”。

Monorepo 的优势是统一构建和共享依赖，但代价是：各个包可能开始互相引用更底层的实现，最终形成一个“看起来分离，其实耦合”的布局。这个模式主要解决“如何把 monorepo 组织成清晰的工程边界”。

## 典型场景

- 一个后台平台同时包含 API、Admin App、SDK、CLI、共享工具包。
- 前端项目需要共享组件、路由、权限、配置和构建约束。
- 多个团队共同维护一套产品，但不希望所有业务代码直接依赖彼此。
- 项目逐渐变大后，构建时间、发布范围和代码耦合都开始失控。

## 来自哪些项目

| 项目 | 证据 | 备注 |
| --- | --- | --- |
| `directus/directus` | `api`、`app`、`sdk`、`packages`、`directus` 分离 | 典型 TypeScript monorepo |
| `payloadcms/payload` | `packages`、`admin`、`db`、`ui` 等共享能力分层 | 更偏全栈平台设计 |
| `yudaocode/yudao-ui-admin-vben` | 多 package / workspace 模式的共享前端分层 | 偏前端平台 monorepo |

## 核心做法

```text
runtime packages
  -> app / api / cli / sdk
shared packages
  -> utils / types / config / hooks / components
core contracts
  -> interface definitions / schema / protocol / auth model
```

关键原则：

- 业务包不直接依赖具体实现细节。
- 共享包只放“稳定、通用、且不含业务特定逻辑”的能力。
- 顶层应用依赖底层能力，但底层能力不反向依赖上层业务。
- 不同包之间通过 contract / types / protocol 接触，而不是直接拿到彼此的实现类或状态。

一句话概括：

“Monorepo 的本质不是把所有代码合并在一个仓库，而是把工程边界保持清晰。”

## 优点

- 统一构建、统一版本、统一注入方式，减少重复配置。
- 多个模块可以共享类型、工具和基础能力。
- 产品开发更容易按能力拆分，不必把全部代码塞进一个后端或一个前端应用中。
- 对多团队协作更友好，边界清晰后容易明确责任归属。

## 代价

- 如果没有清晰的 package boundary，monorepo 会退化成“巨型仓库”。
- 共享包越多，稳定契约越难维护。
- 业务需求的快速增长容易导致底层包被“滥用”。
- 不同 package 之间的依赖关系可能难以观测，容易引入隐式耦合。

## 适合复用到哪里

- 后台平台工程
- 前端平台脚手架
- 全栈应用 monorepo
- 多应用共享组件和配置的组织方式
- 需要统一 API、UI 和 SDK 的系统

## 不适合的情况

- 团队规模很小，项目也非常简单
- 业务边界本身并不复杂，拆分反而增加管理成本
- 项目已经有明显的分体部署策略，monorepo 不是核心价值

## 判断准则

如果一个系统的模块越来越多、多个团队开始共享配置与 UI、同时又难以界定“谁该修改什么”，那就该考虑 monorepo 的边界设计。

但如果边界没有建立，仅仅是“把多个目录放到一个仓库里”，那它仍然只是一个大仓库，不是成熟 monorepo。

## 相关项目卡

- [[directus--directus]]
- [[payloadcms--payload]]
- [[yudaocode--yudao-ui-admin-vben]]
- [[03-patterns/framework-characteristics/README]]
