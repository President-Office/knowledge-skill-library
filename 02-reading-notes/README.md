# Reading Notes

这里保存源码阅读笔记。笔记应该围绕具体模块、调用链、功能点、Issue、PR 或技术问题，不要变成泛泛摘要。

## 当前阅读入口

| 项目 | 已有入口 | 第一篇实质笔记 |
| --- | --- | --- |
| RuoYi/Yudao | [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/README]] | [[02-reading-notes/zhijiantianya--ruoyi-vue-pro/maven-module-structure]] |
| Yudao Cloud | [[02-reading-notes/zhijiantianya--yudao-cloud/README]] | [[microservice-module-map]] |
| ERPNext | [[02-reading-notes/frappe--erpnext/README]] | [[frappe-app-structure]] |
| gin-vue-admin | [[02-reading-notes/flipped-aurora--gin-vue-admin/README]] | [[go-project-structure]] |
| JeecgBoot | [[02-reading-notes/jeecgboot--JeecgBoot/README]] | [[02-reading-notes/jeecgboot--JeecgBoot/maven-module-structure]] |
| Directus | [[02-reading-notes/directus--directus/README]] | [[02-reading-notes/directus--directus/monorepo-structure]] |
| Payload | [[02-reading-notes/payloadcms--payload/README]] | [[02-reading-notes/payloadcms--payload/monorepo-structure]] |
| yudao-ui-admin-vue3 | [[02-reading-notes/yudaocode--yudao-ui-admin-vue3/README]] | [[frontend-module-map]] |
| yudao-ui-admin-vben | [[02-reading-notes/yudaocode--yudao-ui-admin-vben/README]] | [[monorepo-frontend-map]] |

## 推荐目录

```text
02-reading-notes/
└── <owner>--<repo>/
    ├── startup-flow.md
    ├── auth-module.md
    ├── data-model.md
    └── plugin-system.md
```

## 记录要求

- 写清楚阅读目标：为什么读这一段。
- 写清楚证据：源码路径、函数名、配置文件、运行结果。
- 写清楚结论：这段代码如何工作，有什么优缺点。
- 最后沉淀复用点：能否进入 `03-patterns/`。

## 源码阅读方法论（统一模板）

为了避免读源码只停留在“摘抄式笔记”，建议所有阅读笔记统一按这 7 个部分组织：

### 1. 阅读目标

说明为什么读这段代码，以及它在整个项目中的地位。重点回答：

- 它解决什么问题？
- 为什么它值得先读？
- 读它能学到什么能力？

### 2. 入口与证据

列出最关键的源码入口、配置文件和执行链路。通常至少写清：

- 启动入口：如 `main.go`、`Application.java`、`src/index.ts`。
- 核心配置：如 `application.yml`、`router.ts`、`vite.config.ts`。
- 调用链路径：模块 -> 服务 -> 控制器/路由 -> 数据层。

### 3. 关键代码路径

写出最值得看的几个对象，例如：

- 模块职责
- 类或函数签名
- 关键回调/拦截器
- 数据库访问对象
- 权限检查逻辑

不要只写“这里有个接口”，而要写出“它如何被调用、返回什么、为什么这样组织”。

### 4. 设计判断

这是最重要的一层。要回答：

- 它为什么这么设计？
- 是分层、插件化、元数据驱动，还是代码生成？
- 设计上的优点和代价是什么？
- 它和同类项目的差异是什么？

### 5. 实操验证

如果有本地运行或调试记录，需要写出：

- 启动命令
- 配置项
- 观察到的输出
- 具体变更后的结果
- 是否满足原始假设

这样才能把“源码理解”和“运行结论”连在一起，避免纯理论判断。

### 6. 复用价值

把经验从“项目事实”提升成“工程实践”。用一句话说明：

- 这套设计可否复用到别的后台系统？
- 适合什么场景？
- 不适合什么场景？

如果能抽离出一个模式，就应该标记到 [[03-patterns/README]]。

### 7. 风险与反例

任何成熟工程都不是完美方案。要写清：

- 这套设计的痛点是什么？
- 增加了哪些复杂度？
- 在什么场景下会失效？

反例信息往往比“功能介绍”更有价值。

## 推荐写法（最简模板）

```text
## 阅读目标
- 为什么读这一段

## 入口与证据
- 文件路径
- 调用链
- 启动入口

## 关键代码
- 关键模块/函数
- 数据流

## 设计判断
- 优点
- 代价
- 与其他方案的差异

## 实操验证
- 本地运行方式
- 验证结果
- 观察到的问题

## 复用价值
- 哪种场景适用
- 能否抽成模式

## 风险
- 失效条件
- 需要特别注意的坑
```

## 写作约束

- 已创建的笔记必须有实质内容，不能只放标题。
- README 里只有已经存在的笔记使用 Obsidian wikilink。
- 计划中的后续主题可以列出，但不伪装成已存在文件。
- 每篇源码阅读笔记尽量链接一个底层概念，例如 [[solid]]、[[database]]、[[monorepo]]、[[headless-cms]]。
