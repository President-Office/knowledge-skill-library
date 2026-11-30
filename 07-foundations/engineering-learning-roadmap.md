---
type: foundation-map
status: draft
created: 2026-09-30
updated: 2026-09-30
---

# 工程学习路线图

## 目标

这一层不是为了“看更多项目”，而是为了把所有知识沉淀成一条清晰的学习路径：

- 先知道系统是什么
- 再知道关键约束是什么
- 再知道架构范式是什么
- 最后再看具体项目如何落地

它把知识库从“资料堆”变成“认知工具”。

## 一、学习的第一层：系统识别

先问：这个项目到底是什么系统？

### 看这几个问题

- 它的中心对象是什么？
- 它最重要的动作是什么？
- 它的难点是权限，还是状态，还是数据结构？
- 它更像管理系统，还是交易系统，还是平台系统？

### 对应入口

- [[project-classification-matrix]]
- [[common-engineering-system-map]]
- [[06-glossary/system-types]]

### 学习目的

建立“看项目先看类型”的习惯，避免被界面和表象误导。

---

## 二、学习的第二层：约束识别

再问：这是一个什么约束驱动的系统？

### 常见约束

- 权限约束
- 多租户约束
- 数据一致性约束
- 扩展性约束
- 状态流转约束
- 部署和协作约束

### 对应入口

- [[06-glossary/design-constraints]]
- [[system-selection-heuristics]]

### 学习目的

理解系统为什么这样设计，不是因为“技术流行”，而是因为“约束迫使它这样设计”。

---

## 三、学习的第三层：范式识别

再问：它采用了什么设计范式？

### 常见范式

- 代码驱动
- 元数据驱动
- 插件化扩展
- 状态机
- 配置驱动
- monorepo 工程组织

### 对应入口

- [[06-glossary/architecture-patterns]]
- [[03-patterns/README]]

### 学习目的

把“某个项目的设计”抽象成“可迁移的工程范式”。

---

## 四、学习的第四层：项目落地理解

只有在前面三步建立认知后，才去看具体项目的实现细节。

### 适合追踪的项目

- [[zhijiantianya--ruoyi-vue-pro]]：后台管理与权限治理
- [[frappe--erpnext]]：业务系统与状态流转
- [[directus--directus]]：元数据驱动与平台能力
- [[payloadcms--payload]]：内容平台和扩展化建模
- [[jeecgboot--JeecgBoot]]：低代码与配置驱动
- [[zhijiantianya--yudao-cloud]]：多租户 SaaS 设计

### 学习目的

把“宏观认识”还原到真实项目中，理解现实系统如何在约束下落地。

---

## 五、学习的第五层：抽象与迁移

最后要问：

- 这个项目最值得复用的思想是什么？
- 哪些设计可以迁移到其它系统？
- 哪些设计只是某个场景的特例？

### 关注点

- 模块边界
- 抽象层次
- 权限治理
- 数据建模
- 扩展点设计
- 架构部署边界

### 对应入口

- [[07-foundations/README]]
- [[03-patterns/README]]
- [[04-comparisons/README]]

### 学习目的

从“项目理解”上升为“工程判断”和“设计迁移能力”。

---

## 六、最简版阅读顺序

如果你只有一个最短路径，可以按这个顺序：

1. 先看 [[project-classification-matrix]]
2. 再看 [[06-glossary/system-types]]
3. 再看 [[06-glossary/design-constraints]]
4. 再看 [[06-glossary/architecture-patterns]]
5. 最后看具体项目卡片和比较文档

这个顺序非常重要：

不要先盯代码细节，先盯“系统性质和设计冲突”。

---

## 七、学习的最终目标

真正成熟的工程学习，不是“记住几个 framework”，而是：

- 能识别系统类型
- 能识别约束
- 能识别范式
- 能判断项目适合什么，不适合什么
- 能把经验转化为长期工程判断能力

这就是这个知识库最重要的意义。

## 相关入口

- [[engineering-cognition-map]]
- [[project-classification-matrix]]
- [[system-selection-heuristics]]
- [[common-engineering-system-map]]
- [[07-foundations/README]]
