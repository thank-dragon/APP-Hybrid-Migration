# Vue3 + uni-app 目标架构设计方案


## 1. 架构设计目标


本阶段目标：

设计新的跨端 APP 技术架构。


最终实现：

```
一套业务代码

        ↓

Vue3 + TypeScript + uni-app


        ↓


Android APP

iOS APP

H5

微信小程序

```


---

# 2. 整体架构


新 APP 采用分层架构。


整体结构：


```
┌─────────────────────────┐
│        页面层             │
│  Vue3 Pages / Components │
└───────────┬─────────────┘
            │
            ↓
┌─────────────────────────┐
│        业务层             │
│  Hooks / Store / Service │
└───────────┬─────────────┘
            │
            ↓
┌─────────────────────────┐
│        数据层             │
│ API / Storage / Cache    │
└───────────┬─────────────┘
            │
            ↓
┌─────────────────────────┐
│      Native能力层        │
│ Bridge / Plugin          │
└─────────────────────────┘

```


---

# 3. 技术选型


## 前端框架


采用：

```
Vue3
```


原因：

- 组件化能力强
- Composition API适合大型项目
- 与uni-app生态匹配


---

## 开发语言


采用：

```
TypeScript
```


要求：

所有新增代码必须使用 TypeScript。


禁止：

大量使用 any。


---

## 构建工具


采用：

```
Vite
```


原因：

- 开发速度快
- 生态成熟
- Vue3官方推荐


---

## 状态管理


采用：

```
Pinia
```


管理：

- 用户信息
- Token
- 权限
- 全局配置
- 页面状态


---

# 4. 项目目录设计


新项目结构：


```
new-app


├── src

│

├── api

│   接口管理


├── assets

│   静态资源


├── components

│   公共组件


├── composables

│   Vue Hooks


├── config

│   配置文件


├── pages

│   页面


├── modules

│   业务模块


├── stores

│   Pinia状态


├── utils

│   工具类


├── native

│   原生能力封装


├── types

│   TS类型


├── permission

│   权限管理


└── App.vue


```


---

# 5. 页面架构设计


页面禁止全部放在pages目录。


采用业务模块化。


例如：


```
modules


├── user

│

├── pages

│       UserInfo.vue

│

├── components

│

├── api

│

└── store



├── order

│

├── pages

│

├── api

│

└── store


```


---

# 6. 组件设计规范


组件分为三类。


## 6.1 基础组件


位置：

```
components/base
```


例如：

```
BaseButton

BaseDialog

BaseLoading

```


特点：

全项目复用。


---

## 6.2 业务组件


位置：

```
modules/xxx/components
```


例如：

```
OrderCard

UserInfoCard

```


只服务当前业务。


---

## 6.3 原生能力组件


位置：

```
native/components
```


例如：

```
CameraView

MapView

Scanner

```


---

# 7. API架构设计


统一接口管理。


目录：

```
src/api


├── request.ts

├── auth.ts

├── user.ts

├── order.ts

```


---

请求流程：


```
页面

 ↓

业务Service

 ↓

API封装

 ↓

request

 ↓

服务器

```


---

# 8. 请求封装规范


统一封装：

```
request.ts
```


负责：


- BaseURL
- Token
- Header
- 错误处理
- 请求日志
- 超时处理


示例：


```ts
request({
 url:'/user/info',
 method:'GET'
})

```


---

# 9. 状态管理设计


Pinia目录：


```
stores


├── user.ts

├── app.ts

├── permission.ts

├── config.ts

```


---

## user store


负责：

```
用户信息

登录状态

Token

角色权限

```


---

## app store


负责：

```
主题

语言

设备信息

系统配置

```


---

# 10. Native Bridge设计


原生能力统一入口。


目录：

```
src/native

```


结构：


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

调用方式：


```ts
import { native } from '@/native'


native.camera()

native.location()

```


---

# 11. 多端差异处理规范


禁止：

页面大量判断平台。


错误方式：


```ts
if(platform==='ios'){

}

```


---

推荐：


封装平台差异。


例如：


```
native/location


├── h5.ts

├── android.ts

└── ios.ts


```


---

# 12. 环境配置设计


环境：


```
.env.dev

.env.test

.env.prod

```


配置：


```
API地址

环境标识

第三方Key

```


---

# 13. 登录架构设计


统一认证。


流程：


```
用户登录

↓

获取Token

↓

保存Token

↓

请求携带Token

↓

刷新Token

↓

退出登录

```


---

支持：

- APP登录
- H5登录
- 小程序登录


---

# 14. 权限设计


统一管理：


包括：

```
菜单权限

按钮权限

角色权限

接口权限

设备权限

```


---

# 15. 文件上传下载设计


统一封装：


```
utils/file


├── upload.ts

├── download.ts

```


支持：

- APP
- H5
- 小程序


---

# 16. 错误处理规范


统一处理：


```
网络异常

登录过期

权限不足

服务器错误

```


---

# 17. 安全设计


必须考虑：


- Token安全
- 数据加密
- HTTPS
- 敏感信息保护
- APP签名


---

# 18. 架构验收标准


完成后必须满足：


✅ 支持Android

✅ 支持iOS

✅ 支持H5

✅ 支持小程序


✅ 业务代码最大程度复用


✅ 原生能力可扩展


✅ 后续模块可以持续迁移


---

# 当前阶段完成


状态：

目标架构设计完成


下一阶段：

```
03-uniapp-project-standard.md
```


下一阶段内容：

Vue3 + uni-app 新项目工程规范。

包括：

- 项目初始化
- package规范
- 目录规范
- ESLint
- TypeScript规范
- Git规范
- Cursor开发规范

```