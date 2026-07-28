# Vue3 + uni-app 企业级项目目录规范


# 1. 目录设计目标


项目需要支持：


```
Android

iOS

H5

微信小程序

```


同时满足：


- 模块化
- 可扩展
- 易维护
- 多人协作
- 长期演进


---

# 2. 项目根目录


推荐结构：


```
project


├── src

├── public

├── scripts

├── config

├── docs

├── static

├── package.json

├── vite.config.ts

└── README.md


```


---

# 3. src目录设计


核心目录：


```
src


├── api

├── assets

├── components

├── composables

├── config

├── hooks

├── layouts

├── modules

├── native

├── pages

├── router

├── stores

├── styles

├── utils

├── types

├── App.vue

└── main.ts

```


---

# 4. api接口层


目录：


```
api


├── request.ts

├── user.ts

├── common.ts

└── business.ts

```


职责：


负责：

- HTTP请求
- 参数处理
- 返回处理


禁止：

页面直接请求。


---

# 5. components组件层


结构：


```
components


├── base

├── business

├── layout

└── common

```


---

## base


基础组件：


例如：


```
BaseButton

BaseInput

BaseDialog

BaseLoading

```


---

## business


业务组件：


例如：


```
UserCard

OrderCard

TaskItem

```


---

## layout


布局组件：


例如：


```
Header

Tabbar

Sidebar

```


---

# 6. modules业务模块


大型APP推荐模块化。


结构：


```
modules


├── user

├── order

├── message

├── setting

└── xxx


```


每个模块：


```
user


├── api

├── components

├── pages

├── store

├── types

└── index.ts


```


---

# 7. pages页面层


只负责页面组合。


例如：


```
pages


├── login

├── home

├── user

└── order

```


页面禁止：


大量业务逻辑。


---

# 8. stores状态管理


使用Pinia。


结构：


```
stores


├── user.ts

├── app.ts

├── permission.ts

└── cache.ts


```


---

# 9. composables逻辑复用


用于：

组合逻辑。


例如：


```
useRequest

usePermission

usePagination

useUpload

```


---

# 10. hooks目录


用于：

APP生命周期。


例如：


```
useAppInit

useNetwork

useDevice

```


---

# 11. native目录设计


原生能力统一管理。


结构：


```
native


├── index.ts


├── camera.ts


├── location.ts


├── bluetooth.ts


├── push.ts

└── file.ts


```


---

# 12. utils工具目录


结构：


```
utils


├── storage.ts

├── format.ts

├── validate.ts

├── crypto.ts

└── device.ts


```


---

# 13. types类型目录


统一类型。


例如：


```
types


├── api.ts

├── user.ts

├── common.ts

└── native.ts


```


---

# 14. styles样式体系


结构：


```
styles


├── variables.scss

├── mixins.scss

├── reset.scss

└── theme.scss


```


---

# 15. config配置目录


结构：


```
config


├── env.ts

├── app.ts

└── constant.ts


```


---

# 16. assets资源管理


结构：


```
assets


├── images

├── icons

├── fonts

└── css


```


---

# 17. 文件命名规范


## Vue文件


使用：


```
UserInfo.vue

OrderList.vue

```


---

## TS文件


使用：


```
user.ts

order.ts

```


---

## Store


使用：


```
useUserStore.ts

```


---

# 18. 模块开发规范


新增功能必须：


先判断属于：


```
modules

components

utils

native

```


禁止：

随意创建文件。


---

# 19. Cursor创建项目Prompt


复制给Cursor：


```
请根据：

20-project-directory-standard.md


创建Vue3 + uni-app项目基础结构。


要求：


1. 创建完整目录。


2. 配置TypeScript。


3. 配置Pinia。


4. 配置Router。


5. 创建基础组件目录。


6. 创建API目录。


7. 创建Native Bridge目录。


8. 创建统一样式目录。


不要创建业务页面。


完成后输出目录结构。


```


---

# 20. 验收标准


目录满足：


```
模块清晰

职责分离

支持多人开发

支持长期维护

```


---

# 当前阶段完成


完成：

✅ Vue3 + uni-app 企业级目录规范


下一阶段：

```
21-data-migration-strategy.md

```


下一阶段内容：

**旧 APP 数据迁移策略。**

包括：

- 用户数据迁移
- 本地缓存迁移
- SQLite数据迁移
- 离线数据处理
- 新旧APP并行运行方案

```