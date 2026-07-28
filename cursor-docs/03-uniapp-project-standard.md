# Vue3 + uni-app 新项目工程规范


# 1. 项目创建目标


创建新的跨端 APP 项目。


技术体系：

```
Vue3

+

TypeScript

+

uni-app

+

Vite

+

Pinia

```


最终支持：

```
Android

iOS

H5

微信小程序

```


---

# 2. Cursor执行要求


当前阶段：

你作为：

- Vue3架构师
- uni-app高级工程师
- 前端工程化负责人


执行任务：


创建新的：

```
new-app
```


要求：

必须按照本文档规范创建。


---

# 3. 项目初始化要求


创建项目：


```
new-app

```


技术：


```
Vue3

TypeScript

Vite

```


---

# 4. 项目基础依赖


核心依赖：

```
vue

vue-router

pinia

typescript

vite

```


---

# 5. 项目目录规范


最终目录：


```
new-app


├── src

│

├── api

│

├── assets

│

├── components

│

├── composables

│

├── config

│

├── constants

│

├── modules

│

├── pages

│

├── stores

│

├── utils

│

├── native

│

├── permission

│

├── types

│

└── App.vue



├── static


├── manifest.json


├── pages.json


├── package.json


├── tsconfig.json


└── vite.config.ts


```


---

# 6. 目录职责说明


## api


负责接口。


例如：

```
api

├── request.ts

├── login.ts

├── user.ts

└── common.ts

```


禁止：

页面直接调用请求。


错误：


```ts
uni.request()

```


正确：

```
page

↓

service

↓

api

↓

request

```


---

# components


公共组件。


结构：


```
components


├── common

├── form

├── layout

└── business

```


---

# composables


Vue3 Hooks。


例如：

```
useUser.ts

usePermission.ts

useLoading.ts

```


---

# modules


业务模块。


大型业务必须模块化。


例如：

```
modules


├── user


├── order


├── message


└── setting

```


---

# pages


只存放页面入口。


不要存放大量业务逻辑。


例如：


```
pages


├── index

│   index.vue


├── login

│   login.vue


```


---

# stores


Pinia状态。


结构：


```
stores


├── user.ts

├── app.ts

├── permission.ts

```


---

# native


原生能力封装。


例如：

```
native


├── index.ts

├── camera.ts

├── location.ts

├── bluetooth.ts

├── push.ts

└── payment.ts

```


---

# types


TypeScript类型。


例如：

```
types


├── api.ts

├── user.ts

├── common.ts

```


---

# 7. TypeScript规范


要求：

开启严格模式。


tsconfig：


```
strict:true

```


---

禁止：

大量：

```ts
any
```


必须定义类型。


例如：


错误：

```ts
let user:any

```


正确：

```ts
interface User {

 id:number

 name:string

}

```


---

# 8. Vue3开发规范


统一使用：

Composition API。


推荐：


```vue
<script setup lang="ts">


</script>

```


---

禁止：

Options API大量使用。


---

# 9. 组件规范


组件命名：

PascalCase。


例如：

```
UserCard.vue

OrderList.vue

```


---

组件内部结构：


```
<script setup>


imports


types


props


state


methods


watch


</script>


<template>


</template>


<style scoped>


</style>

```


---

# 10. CSS规范


推荐：

Scoped。


例如：


```vue
<style scoped>

.container{

}

</style>
```


---

禁止：

全局污染。


---

# 11. Pinia规范


所有全局状态：

必须进入store。


例如：

用户：


```
stores/user.ts

```


---

禁止：

多个页面：

自己维护用户状态。


---

# 12. 环境配置规范


建立：


```
.env.dev

.env.test

.env.prod

```


配置：


```
VITE_API_URL

VITE_APP_ENV

```


---

# 13. ESLint规范


配置：

```
eslint

```


要求：

提交代码前检查。


---

# 14. Prettier规范


统一格式。


包括：

- 缩进
- 引号
- 分号
- 换行


---

# 15. Git规范


分支：


```
main

develop

feature/xxx

bugfix/xxx

```


---

提交格式：


```
feat:

fix:

refactor:

docs:

test:

```


---

# 16. Cursor开发规范


Cursor修改代码时：


必须：

先说明：

```
修改目的

影响范围

修改文件

风险

测试方式

```


然后执行。


---

# 17. 项目初始化验收


完成后检查：


## 工程

✅ 项目启动成功


```
npm run dev

```


---

## 类型

✅ TypeScript正常


---

## 构建


H5：

```
npm run build:h5

```


---

## APP


能够生成：

```
Android

iOS

```


---

# 18. 当前阶段完成


完成：

✅ Vue3 + uni-app基础工程规范


下一阶段：


```
04-module-migration-plan.md

```


内容：

业务模块迁移计划。


包括：

- 模块拆分方法
- 迁移优先级
- 页面迁移顺序
- 每个模块Cursor执行Prompt


```