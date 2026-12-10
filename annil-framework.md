# Annil 框架使用规范

> 适用范围：使用 **Annil** 进行微信小程序原生开发的 TypeScript 项目。
> 本规范面向参与本项目的开发者与 AI 编码 Agent，用于统一组件组织、类型约束、状态管理与模板写法。
> 标注 [MUST] 为强制约束，违反即视为不合规；标注 [SHOULD] 为推荐做法；标注 [FORBID] 为红线，禁止出现。
> 版本说明：本规范以 Annil 当前主推 API（DefineComponent / SubComponent / CreateComponentType）为准；若项目使用的版本接口名不同，请替换为项目实际 API，不得凭记忆杜撰。

---

## 0. 前置约定

- 小程序基础库版本 [MUST] >= 2.11.0。
- 依赖 [MUST] 通过 npm 安装并在开发者工具中「构建 npm」后方可使用：
  - 必装：npm i annil
  - TS 开发：npm i -D typescript hry-types miniprogram-api-typings
  - 使用全局状态管理：npm i mobx
- 使用 mobx 时 [MUST] 知悉：在「构建 npm」前需处理 node_modules/mobx/dist/index.js 中的 process is not defined 问题（仅保留生产分支或做环境垫片），否则构建报错。
- Annil 的所有 API 都是原生 API 的语法糖，[SHOULD] 渐进式使用，不要求一次性重构整个项目。

---

## 1. 组件组织

Annil 的核心模型是 根组件 + 子组件（可选），且组件逻辑与 WXML 标签一一对应。

- [MUST] 每个组件通过 DefineComponent 构建；其返回值是一个「组件类型」，应作为类型在子组件引用处传递。
- [MUST] 当某组件被作为子组件嵌入另一组件时，父组件通过 SubComponent 声明，并 [MUST] 传入子组件的组件类型，以获得类型提示与类型检测。
- [SHOULD] 复杂组件优先拆分为「根组件 + 多个子组件」，让每段逻辑对应明确的 WXML 标签，避免单文件内多组件逻辑耦合。
- [MUST] 组件嵌套任意层、任意层数据类型变化时，相关组件类型应能被感知——即类型必须沿 DefineComponent 返回值逐层向上传递，不得中途用 any 断开。

---

## 2. 类型约束（Annil 的价值核心）

Annil 通过 TS 类型系统对「代码规范」做强制约束，这是使用本框架的首要理由，[MUST] 充分利用而非绕过。

- [MUST] 开发语言使用 TypeScript；提交前须保证 tsc --noEmit（或 --watch）无类型报错。
- [FORBID] setData 一个未在组件 data / properties 中声明的字段。
- [FORBID] this.triggerEvent('name', unknown) 派发未在组件类型中声明的事件名或载荷类型。
- [FORBID] 为图省事给组件类型、props、事件载荷标注 any / 随意 as 断言绕过约束。确需放宽时 [MUST] 写明原因注释。
- [MUST] 适配第三方 UI 组件库时，使用 CreateComponentType 泛型按组件文档快速书写组件类型，使第三方组件融入 Annil 类型模型。
- [SHOULD] 优先复用内置类型库（原生组件类型库、常用第三方组件库类型），缺失类型时再自行书写临时组件类型。
- [SHOULD] 类型补丁应来自 hry-types / annil 提供的类型，[FORBID] 直接修改 node_modules 内第三方类型声明文件。

> 提示：若发现内置 / 补丁类型缺失或与官方类型不符，应记录到「项目自定义约束」或向框架发起类型补全，而不是在业务代码里写 as any。

---

## 3. 状态管理

Annil 在组件构建 API 中内置 computed、watch 与 store（基于 mobx 的全局响应式数据）。

- [SHOULD] 组件内派生数据用 computed 声明，避免在多个 methods 中重复计算。
- [SHOULD] 跨组件 / 全局共享的可响应式数据放入 store（mobx），组件通过 store 订阅，而非层层透传 props。
- [MUST] 仅在确有跨组件共享需求时才引入全局 store；[FORBID] 把组件私有状态塞进全局 store 造成状态泄漏。
- [MUST] 使用 watch 监听 data / properties 变化时，回调内只触发必要的副作用或 setData，[FORBID] 在 watch 中无节制地连锁修改被自身监听的数据（防止循环触发）。
- [SHOULD] mobx 的 action / 状态修改集中封装，组件方法内不直接散落 mutation 逻辑。

---

## 4. WXML 与 JSON 约定

- [MUST] WXML 中自定义组件的标签名、属性名必须与组件 properties / 类型定义严格一致。
- [MUST] 组件 json 中的 usingComponents 导入路径与被引用组件实际目录一致。
- [SHOULD] 推荐安装 Annil 的 VSCode 插件：在 TS 开发时自动检测组件 .wxml 与 .json 的错误并支持一键修复，避免手写自定义组件属性与导入地址。
- [MUST] 模板中绑定事件名须与组件 methods / 类型声明一致；[FORBID] 在 WXML 绑定未声明的事件处理函数。

---

## 5. 命名与目录结构

- [SHOULD] 组件目录与组件名一致，采用统一的大小写与分隔风格（如 kebab-case 目录 + 同名 .wxml/.ts/.json/.wxss）。
- [SHOULD] store 集中放在约定目录（如 store/），组件通过统一入口引入，避免散点 import。
- [MUST] 同一项目内 props、事件、方法的命名风格保持一致，遵循项目已有的命名约定；新建组件时参考邻近组件的写法。

---

## 6. 给 AI Agent 的红线清单（生成代码前必读）

为 Annil 项目生成 / 修改代码时，[MUST] 遵守：

1. 使用 DefineComponent 构建组件，子组件用 SubComponent 并传入子组件类型，不得断开类型链。
2. 第三方组件通过 CreateComponentType 适配类型，不裸用第三方组件而不声明类型。
3. 绝不 setData 未声明字段；绝不 triggerEvent 未声明的事件名 / 载荷。
4. 绝不用 any / 随意断言绕过类型约束；放宽须注释原因。
5. 保证 tsc --noEmit 通过后再视为完成。
6. 全局状态只放真正跨组件共享的数据，进 store 须有明确理由。
7. 模板里的标签名、属性、事件名与类型 / methods 严格对应。
8. 接口名称以项目实际安装的 Annil 版本为准，不确定的 API 一律先核对或询问，禁止臆造。

---

## 7. 项目自定义约束

各项目可在此之上补充业务专属规则（目录结构、组件拆分粒度、store 划分、提交规范等），但 [MUST] 不得与本通用规范冲突；如有冲突，以本规范的 [MUST] / [FORBID] 为准，并在项目 AGENTS.md 中显式声明差异及原因。
