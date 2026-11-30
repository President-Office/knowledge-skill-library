---
type: open-source-project
status: active
source: gitee
repo: zhijiantianya/ruoyi-vue-pro
homepage: https://gitee.com/zhijiantianya/ruoyi-vue-pro
license: MIT
language: Java / TypeScript / Vue
tags: [ruoyi, yudao, spring-boot, mybatis-plus, vue, admin, saas, workflow]
created: 2026-06-30
updated: 2026-06-30
---

# zhijiantianya/ruoyi-vue-pro

## 一句话定位

`ruoyi-vue-pro` 是芋道源码维护的企业级后台管理系统与业务中台脚手架，核心价值是把 Spring Boot、MyBatis Plus、Vue 管理端、权限体系、多租户、工作流、支付、商城、CRM、ERP、MES、IM、IoT、AI 等模块放在一个可二次开发的工程体系里。

## 为什么学它

- 它是国内 Java 后台管理系统生态中非常典型的工程样本，适合学习企业后台的模块拆分、权限模型、代码生成、租户隔离、业务模块扩展方式。
- 它比普通脚手架更接近真实业务系统：不仅有系统管理，还有支付、商城、会员、CRM、ERP、流程、报表等模块。
- 它适合作为以后阅读国内 Java SaaS / 中后台 / 低代码 / 业务平台项目的基准参照。
- 当前知识库后续可以围绕它沉淀一批可复用模式：RBAC、数据权限、多租户、代码生成、模块化 Maven、后台前端组织、业务插件边界。

## 最值得学习的三条能力

### 1. 企业后台的工程化能力

它最有价值的地方，不是某一个模块，而是把一个典型企业后台系统的工程骨架完整搭出来了：

- 菜单与路由
- 用户、角色、部门、岗位
- 数据权限和业务权限
- CRUD 模板和代码生成
- 多模块 Maven 组织
- 服务层、Mapper 层、VO 层的分层方式

这使它很适合拿来做“企业后台系统设计”的标杆阅读。

### 2. 业务中台的模块扩展模式

它不是单纯的系统管理平台，而是一个“业务围绕系统管理展开”的中台样本。这个特征很重要：

- 系统管理是底座。
- 各业务模块可以独立演进。
- 每个业务模块的代码边界和服务边界需要清晰。

这套思路非常适合类比到自建 SaaS、B端管理平台和内部中台平台。

### 3. 真实业务系统的处理方式

相比纯框架/脚手架，RuoYi/Yudao 更接近真实业务系统：

- 订单、支付、会员、支付回调
- 运营与营销页面
- 报表与统计
- 工作流与审批
- 租户和权限隔离

也正因如此，它更适合用来理解“真实业务系统如何被工程化表达”。

## 不该把它误解成什么

这个项目不能简单理解为“一个后台模板”，也不能把它等同于“低代码平台”。它的真实价值在于：

- 架构是可复用的工程范式
- 代码生成是工程效率工具
- 业务模块是现实系统复刻方式
- 权限和租户是企业级系统的核心约束

如果只是把它当成一个可直接拿来上线的模板，那么很多企业级细节会被忽略，比如：

- 数据权限在业务层是否真的收口
- 复杂流程如何在代码中保持可维护
- 多租户如何在微服务和缓存层真正隔离
- 业务对象如何从平台能力扩展到真实业务闭环

## 真实学习难点

真正读它时，难点不在“有多少模块”，而在“哪些能力值得直接复用”。

最典型的难点包括：

- 确认哪些部分是框架能力，哪些部分是业务实现
- 识别多模块之间的边界是否清晰
- 看数据权限、按部门查询、多租户过滤是否真的贯穿所有业务链路
- 评估代码生成是否减少了理解成本，还是制造了更强耦合
- 区分“平台模板”和“真实业务系统”的差异

这也是它最适合被作为知识库中的标准项目：它要求你从“项目看起来很大”提升到“判断哪些东西值得复制、哪些只是为了业务需求做了妥协”。

## 技术栈初判

| 层次 | 技术 |
| --- | --- |
| 后端 | [[Spring Boot]]、[[MyBatis Plus]]、[[Maven]] 多模块 |
| 前端 | [[Vue]]、[[Element Plus]] 系列后台管理界面 |
| 权限 | [[RBAC]]、[[数据权限]] |
| 平台能力 | [[SaaS]] [[多租户]]、[[三方登录]]、[[支付]]、[[工作流]]、[[报表]] |
| 业务模块 | [[Mall]]、[[Member]]、[[crm]]、[[erp]]、[[mes]]、[[WMS]]、[[MP]]、[[IM]]、[[IoT]]、[[AI]] |

## 仓库目录入口

关键顶层结构：

```text
ruoyi-vue-pro/
├── .gitee
├── .github
├── .image
├── script
├── sql
├── yudao-dependencies
├── yudao-framework
├── yudao-module-ai
├── yudao-module-bpm
├── yudao-module-crm
├── yudao-module-erp
├── yudao-module-im
├── yudao-module-infra
├── yudao-module-iot
├── yudao-module-mall
├── yudao-module-member
├── yudao-module-mes
├── yudao-module-mp
├── yudao-module-pay
├── yudao-module-report
├── yudao-module-system
├── yudao-module-wms
├── yudao-server
├── yudao-ui
├── LICENSE
├── README.md
├── lombok.config
└── pom.xml
```

## 第一阶段阅读路线

### 1. 先读工程边界

目标：搞清楚 Maven 多模块如何组织，哪些是框架层，哪些是业务模块，启动入口在哪里。

优先阅读：

- 根目录 `pom.xml`
- `yudao-dependencies`
- `yudao-framework`
- `yudao-server`
- `yudao-ui`

关联知识节点：

- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/maven-module-structure]]
- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/startup-flow]]
- [[Maven]]
- [[Spring Boot]]
- [[module-boundary-design-principles]]

### 2. 再读系统基础能力

目标：把后台管理系统最核心的权限、租户、菜单、用户、部门、岗位、字典、操作日志等基础能力读清楚。

优先阅读：

- `yudao-module-system`
- `yudao-module-infra`
- `yudao-framework`

关联知识节点：

- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/rbac-and-menu]]
- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/tenant-model]]
- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/codegen-flow]]
- [[RBAC]]
- [[数据权限]]
- [[多租户]]
- [[代码生成]]

### 3. 选择一个业务模块深读

建议先从 `pay` 或 `mall` 选一个，因为它们比纯系统模块更接近真实业务流程。

候选：

- `yudao-module-pay`：支付渠道、支付订单、回调、退款、通知。
- `yudao-module-mall`：商品、订单、会员、营销。
- `yudao-module-bpm`：Flowable 工作流接入。
- `yudao-module-crm`：业务对象、跟进、客户关系。

关联知识节点：

- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/business-module-flow]]
- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/data-model-and-table-relations]]
- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/api-service-mapper-path]]
- [[支付]]
- [[Mall]]
- [[crm]]
- [[工作流]]
- [[database]]
- [[API]]

## 核心问题清单

- [ ] 根 `pom.xml` 如何组织模块依赖？
- [ ] `yudao-framework` 和各业务模块之间的边界是什么？
- [ ] 后端启动入口和自动配置链路是什么？
- [ ] RBAC 的用户、角色、菜单、权限标识如何关联？
- [ ] 数据权限是通过 AOP、SQL 拼接、Mapper 拦截还是业务手写实现？
- [ ] 多租户字段如何注入、过滤和绕过？
- [ ] 代码生成器如何从表结构生成 Controller、Service、Mapper、VO、前端页面？
- [ ] 前端菜单、路由、权限按钮如何和后端权限体系对齐？
- [ ] 支付模块的订单、渠道、回调、退款如何建模？
- [ ] 哪些模块适合直接复用，哪些只适合作为参考？

## 可沉淀模式

后续优先沉淀到 `03-patterns/` 的方向：

- Java 后台 Maven 多模块边界设计。
- RuoYi/Yudao 风格的 Controller / Service / Mapper / VO 分层。
- RBAC 与菜单权限模型。
- 数据权限与多租户隔离。
- 代码生成器的输入输出模型。
- 支付模块的渠道适配器设计。
- 后台管理前端的动态路由和按钮权限。

## 当前判断

这个项目适合长期作为“国内 Java 企业后台系统样本库”来读，不适合一次性从头读到尾。更好的学习方式是：

1. 先建立工程地图。
2. 读透系统基础模块。
3. 选择一个业务模块深挖。
4. 把每个模块的模式抽到 `03-patterns/`。
5. 和 ERPNext、Directus、Baserow、Supabase 等项目做横向比较，形成后台系统/业务平台选型判断。

## 相关笔记

- [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/README]]
- [[05-practice-labs/zhijiantianya--ruoyi-vue-pro/local-setup]]
- [[diy-page-runtime-boundary]]
