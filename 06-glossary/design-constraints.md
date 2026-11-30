---
type: glossary
status: draft
created: 2026-09-30
updated: 2026-09-30
---

# 设计约束

## 工程最重要的不是“功能”，而是“约束”

一个系统怎么设计，很大程度上由它面对的约束决定。不同系统的关键约束不同：

- 权限是否复杂？
- 数据是否需要隔离？
- 业务流程是否存在状态流转？
- 未来是否需要扩展更多模块？
- 是否必须支持多租户？
- 是否需要做标准化平台，而不是单一业务系统？

设计能力，往往就是在约束中做取舍。

## 1. 权限约束

### 核心问题

- 用户要看什么？
- 用户能干什么？
- 谁能访问哪些资源？
- 到底是页面权限、功能权限、还是数据权限？

### 典型项目

- [[zhijiantianya--ruoyi-vue-pro]]
- [[jeecgboot--JeecgBoot]]
- [[flipped-aurora--gin-vue-admin]]

### 设计范式

- RBAC
- 角色与菜单权限
- 数据范围控制
- 组织/部门/租户权限

## 2. 多租户约束

### 核心问题

- 多个客户是否共享一套代码和数据库？
- 客户数据是否需要完全隔离？
- 配置和权限是否按租户分开？

### 典型项目

- [[zhijiantianya--yudao-cloud]]
- [[directus--directus]]

### 设计范式

- 租户上下文
- 数据过滤
- 配置隔离
- 缓存命名空间与消息隔离

## 3. 数据一致性约束

### 核心问题

- 事务之间是否存在强一致性要求？
- 账务、库存、状态更新是否必须保证顺序和一致性？
- 是否允许最终一致？

### 典型项目

- [[frappe--erpnext]]
- [[zhijiantianya--ruoyi-vue-pro]]

### 设计范式

- 事务边界
- 状态机
- 审计日志
- 不可变账务流
- 交易闭环设计

## 4. 扩展性约束

### 核心问题

- 是否以后还要插入更多模块？
- 是否需要插件、hook、扩展点？
- 是否允许客户自行扩展？

### 典型项目

- [[directus--directus]]
- [[payloadcms--payload]]
- [[jeecgboot--JeecgBoot]]

### 设计范式

- 插件系统
- 扩展点
- hooks / flows
- contract / adapter
- stable public interface

## 5. 业务状态约束

### 核心问题

- 一个对象有几个状态？
- 哪些状态下允许什么操作？
- 如何处理审批、驳回、撤回、回滚？

### 典型项目

- [[frappe--erpnext]]
- [[zhijiantianya--ruoyi-vue-pro]]

### 设计范式

- 状态机
- 审批流
- 事件驱动事项
- 审计日志

## 6. 部署和工程复杂度约束

### 核心问题

- 是单体应用，还是模块/服务/monorepo？
- 团队规模多大？
- 开发协作如何组织？
- 构建和发布如何管理？

### 典型项目

- [[directus--directus]]
- [[yudaocode--yudao-ui-admin-vben]]
- [[zhijiantianya--yudao-cloud]]

### 设计范式

- monorepo
- 模块化工程
- 共享 package
- service boundary
- runtime distribution

## 7. 许可证约束

### 核心问题

- 能不能拿来做商用？
- 能不能闭源？
- 是否需要公开代码？
- 是否能作为底座二次开发？

### 典型项目

- [[directus--directus]]
- [[frappe--erpnext]]
- [[zhijiantianya--ruoyi-vue-pro]]

### 设计范式

- permissive license
- copyleft / GPL concern
- commercial evaluation

## 结论

所有工程设计的根源，都在“约束”里。真正成熟的工程理解，不是看功能多不多，而是能看出：

- 哪些约束决定了系统核心设计
- 哪些约束在不同项目之间反复出现
- 哪些设计是一种成熟范式，哪些只是某个项目的短期妥协

## 相关内容

- [[06-glossary/system-types]]
- [[03-patterns/access-control/rbac-with-data-scope]]
- [[03-patterns/architecture/multi-tenant-boundary]]
- [[03-patterns/workflow/workflow-approval-pattern]]
