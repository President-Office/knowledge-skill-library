# Patterns

这里保存从多个开源项目中提炼出的可复用工程模式。只有跨项目有价值的经验才放进来。

## 适合放入的内容

- 架构模式：插件系统、权限模型、多租户、任务调度、事件驱动。
- 代码组织：模块边界、目录结构、领域服务、适配器设计。
- 工程实践：测试策略、CI/CD、配置管理、版本发布。
- 产品实现：后台管理、工作流、低代码、CMS、支付、通知。

## 不适合放入的内容

- 某个项目的临时运行报错。
- 只对单一项目有效的目录说明。
- 没有证据支撑的泛泛结论。

## 模式沉淀框架

这里的目标不是“记录一个项目做了什么”，而是提炼“以后能复用的工程判断”。建议把模式分成 5 类：

### 1. 架构模式

描述系统的整体组织方式，例如：

- 插件式扩展
- 元数据驱动后台
- 业务中台分层
- 单体应用 / 微服务 / 混合架构
- API + Admin App + SDK 三层设计

适合放在这里的内容包括：

- 架构的边界如何切分
- 优点、代价和适用场景
- 典型工程案例

### 2. 代码组织模式

关注的是模块边界、目录结构、职责划分以及工程治理，例如：

- monorepo 组织方式
- service / controller / mapper / model 分层方式
- API 层与前端管理端的边界
- 共享包与业务包的拆分

这类模式通常适合从 `01-projects` 和 `02-reading-notes` 里抽离。

### 3. 数据模型与权限模式

尤其适合后台系统、低代码、CMS、ERP 等项目：

- 代码生成 vs 元数据驱动
- 表字段配置 vs 硬编码 schema
- RBAC / 组织权限 / 多租户 / 自定义角色
- 资源级权限和字段级权限

这类问题非常值得沉淀，因为它们跨项目反复出现。

### 4. 工程实践模式

包括：

- 本地开发、测试、部署方式
- 配置管理方式
- CI/CD 和发布策略
- 版本管理和扩展机制
- 缓存、任务队列、日志和监控等工程能力

### 5. 反例与坑点记录

这是最容易被忽略但最有价值的一类。

建议专门记录：

- 哪些设计看起来很强，但在真实业务中失效
- 为什么项目容易出现“功能能做，但维护性差”
- 哪些架构适合原型，不适合产品化
- 哪类“低代码/平台化方案”会带来耦合和边界模糊

这样可以避免知识库只停留在“好看设计”层面。

## 评判一个模式是否值得进入模式库

一个记录只有在下面条件都满足时才值得留：

- 它不是某个项目的临时现场解法。
- 它跨项目出现过至少两次以上。
- 它有明确的适用场景和限制。
- 它对后续工程判断有复用价值。

## 模式索引

| 模式 | 来源项目 | 适用场景 | 文档 |
| --- | --- | --- | --- |
| 框架特点总览 | 当前已收录项目 | 快速理解每个框架的核心特点和学习切入点 | [[03-patterns/framework-characteristics/README]] |
| DIY 页面运行时边界 | `zhijiantianya/ruoyi-vue-pro` + `yudao-mall-uniapp` | 判断低代码/装修系统能否替代真实业务页面 | [[diy-page-runtime-boundary]] |
| 元数据驱动后台平台 | `directus/directus` + `payloadcms/payload` + `frappe/erpnext` | 认识数据库优先后台与 API 平台的设计方法 | [[03-patterns/architecture/metadata-driven-admin-platform]] |
| 插件扩展边界设计 | `directus/directus` + `payloadcms/payload` + `JeecgBoot` | 处理平台扩展、hooks 与插件边界治理 | [[03-patterns/architecture/plugin-extension-boundary]] |
| Monorepo 边界设计 | `directus/directus` + `payloadcms/payload` + `yudao-ui-admin-vben` | 处理多模块工程的依赖边界与共享包治理 | [[03-patterns/engineering/monorepo-boundary-design]] |
| RBAC + 数据范围控制 | `ruoyi-vue-pro` + `JeecgBoot` + `gin-vue-admin` | 做企业后台权限和数据隔离设计 | [[03-patterns/access-control/rbac-with-data-scope]] |
| 工作流审批模式 | `frappe/erpnext` + `JeecgBoot` + `ruoyi-vue-pro` | 把状态机、审批、事件和审计抽象出来 | [[03-patterns/workflow/workflow-approval-pattern]] |
| 多租户边界设计 | `yudao-cloud` + `directus/directus` + `payloadcms/payload` | 设计 SaaS / 企业级租户隔离 | [[03-patterns/architecture/multi-tenant-boundary]] |
| 待添加 | - | - | - |
