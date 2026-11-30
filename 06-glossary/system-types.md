---
type: glossary
status: draft
created: 2026-09-30
updated: 2026-09-30
---

# 系统类型

## 这是一个什么类型的系统？

判断一个项目最重要的第一步，不是看它用了什么技术，而是看它解决的根本问题。不同系统类型的工程约束完全不同。

## 1. 企业后台 / 管理系统

### 定义

面向内部管理、运营、配置、业务处理的系统，通常包括：

- 用户与角色
- 菜单与路由
- 权限控制
- 表单与列表
- 业务对象管理
- 审计与日志

### 典型项目

- [[zhijiantianya--ruoyi-vue-pro]]
- [[jeecgboot--JeecgBoot]]
- [[flipped-aurora--gin-vue-admin]]

### 核心关注点

- 权限与菜单体系
- 代码生成和工程组织
- 业务模块拆分
- 维护成本和扩展性

### 典型设计范式

- RBAC
- 模块化服务架构
- 配置化菜单和路由
- 代码生成
- 业务中台分层

## 2. ERP / 业务套件

### 定义

面向真实业务闭环的系统，通常覆盖：

- 采购
- 销售
- 生产
- 库存
- 会计
- 客户关系
- 采购到付款、销售到收款

### 典型项目

- [[frappe--erpnext]]

### 核心关注点

- 交易闭环
- 单据状态和流程
- 会计和库存一致性
- 业务对象和规则约束
- 账务日志与审计

### 典型设计范式

- DocType / metadata-driven business model
- 状态机
- 事务与账务一致性
- 事件触发与规则引擎
- 业务域拆分

## 3. CMS / 内容平台

### 定义

管理内容、模板、字段、审核、发布和展示的系统，通常更关注内容结构和内容流转。

### 典型项目

- [[directus--directus]]
- [[payloadcms--payload]]

### 核心关注点

- 内容结构定义
- 字段和关系建模
- 审核与发布流程
- 展示层和数据层解耦

### 典型设计范式

- Headless CMS
- metadata-driven content model
- API-first content delivery
- 动态字段与布局

## 4. 数据库优先平台 / Admin Platform

### 定义

不先写业务代码，而是先从数据库和 schema 出发，生成管理后台、API 和权限系统。

### 典型项目

- [[directus--directus]]
- [[payloadcms--payload]]

### 核心关注点

- 数据模型驱动 UI
- API 自动生成
- 权限与集合配置
- 扩展与插件机制

### 典型设计范式

- database-first architecture
- metadata-driven admin
- schema introspection
- platform abstractions

## 5. 低代码 / 零代码平台

### 定义

让业务人员在更高层面描述流程、表单、报表、模块，而不是直接写大量代码。

### 典型项目

- [[jeecgboot--JeecgBoot]]

### 核心关注点

- 代码生成
- 在线表单
- 工作流与审批
- 报表与BI
- AI 辅助开发

### 典型设计范式

- 配置驱动
- 模板生成
- 工作流引擎
- 自动化脚手架

## 6. SaaS / 多租户平台

### 定义

一套系统同时服务多个租户或组织，并控制资源、权限、数据边界。

### 典型项目

- [[zhijiantianya--yudao-cloud]]
- [[directus--directus]]

### 核心关注点

- 租户隔离
- 数据边界
- 配置隔离
- 权限和资源分离
- 可扩展性

### 典型设计范式

- 多租户边界设计
- 统一平台 + 分隔配置
- 数据过滤与上下文绑定

## 7. 前端后台底座

### 定义

关注后台管理端的脚手架、路由、权限、组件、状态和工程组织。

### 典型项目

- [[yudaocode--yudao-ui-admin-vue3]]
- [[yudaocode--yudao-ui-admin-vben]]

### 核心关注点

- 路由与权限绑定
- UI 组件和布局
- monorepo 分包
- 共享工程能力

### 典型设计范式

- 前端平台化
- monorepo 工程组织
- 共享 UI package
- 统一权限和配置层

## 总结

系统类型决定了一个项目的核心约束和设计重点。理解类型，是看懂一个项目最关键的一步。所有技术、代码、模块、流程，最终都要服务于这个类型的核心问题。

## 相关内容

- [[03-patterns/architecture/metadata-driven-admin-platform]]
- [[03-patterns/access-control/rbac-with-data-scope]]
- [[03-patterns/engineering/monorepo-boundary-design]]
- [[03-patterns/workflow/workflow-approval-pattern]]
