# 用户认证体系设计方案


# 1. 设计目标


将旧 APP 用户体系迁移到：

```
Vue3

+

uni-app

+

统一认证服务

```


实现：

```
一次登录

多端使用


```


支持：

- APP登录
- H5登录
- 小程序登录
- Token续期
- 权限控制
- 自动登录


---

# 2. 用户认证整体架构


整体流程：


```
用户


↓

登录页面


↓

Auth Service


↓

认证接口


↓

获取Token


↓

保存Token


↓

请求业务接口


↓

返回数据


```


---

# 3. 认证模块目录设计


```
src


├── auth


│

├── api

│    auth.ts


├── store

│    auth.ts


├── service

│    authService.ts


├── utils

│    token.ts


└── types

     auth.ts


```


---

# 4. 登录方式分析


Cursor需要分析旧APP：


包括：


## 账号密码登录


例如：


```
username

password

```


---

## 手机验证码登录


例如：


```
phone

smsCode

```


---

## 第三方登录


例如：


```
微信

Apple

企业账号

OAuth

```


---

# 5. 登录流程设计


标准流程：


```
用户输入账号密码


↓

调用login接口


↓

服务器验证


↓

返回Token


↓

保存Token


↓

获取用户信息


↓

进入首页


```


---

# 6. Token设计


Token包含：


```
accessToken

refreshToken

expireTime

```


---

# 7. Token生命周期


流程：


```
登录


↓

保存Token


↓

请求携带Token


↓

Token过期


↓

refreshToken


↓

继续访问


```


---

# 8. Token存储设计


## APP端


优先：


```
Keychain

Android Keystore

```


避免：

明文保存。


---

## H5


使用：


```
localStorage

```


---

## 小程序


使用：

```
uni storage

```


---

# 9. Auth Store设计


Pinia：

```
stores/auth.ts

```


管理：


```
token

refreshToken

userInfo

roles

permissions

loginStatus

```


---

示例结构：


```ts
interface AuthState {


token:string


userInfo?:UserInfo


roles:string[]


permissions:string[]


}

```


---

# 10. 自动登录


APP启动：


执行：


```
App.vue

↓

检查Token

↓

验证有效性

↓

自动进入首页

```


---

# 11. 退出登录


流程：


```
用户点击退出


↓

调用logout接口


↓

清除Token


↓

清除用户缓存


↓

跳转登录页


```


---

# 12. 用户信息管理


用户信息包括：


```
用户ID

姓名

头像

角色

组织

权限

配置

```


---

存储位置：


```
Pinia

+

Storage

```


---

# 13. 权限系统设计


支持：


## 页面权限


控制：

```
是否进入页面

```


---

## 按钮权限


控制：


```
新增

删除

修改

审核

```


---

## 数据权限


控制：


```
查看范围

组织范围

```


---

# 14. 路由权限设计


流程：


```
进入页面


↓

检查Token


↓

检查权限


↓

允许进入


```


---

# 15. 权限指令设计


例如：


```html
<button
 v-permission="'user:add'"
>

新增

</button>

```


---

# 16. 多端登录差异


## APP


可能包含：


```
设备ID

APP版本

设备信息

```


---

## H5


包含：


```
浏览器信息

Cookie

```


---

## 小程序


包含：

```
openid

unionid

```


---

# 17. 安全设计


必须考虑：


## Token安全


- HTTPS
- 加密存储
- 生命周期管理


---

## 防止重复登录


支持：

```
设备管理

登录记录

强制退出

```


---

# 18. 旧APP迁移分析要求


Cursor需要扫描：


```
登录页面

登录接口

Token处理

用户缓存

权限代码

退出逻辑

```


输出：


```
user-auth-analysis.md

```


---

# 19. Cursor执行Prompt


```
开始分析旧APP用户认证体系。


执行：


1. 找出登录入口。


2. 找出登录接口。


3. 找出Token保存位置。


4. 找出用户信息存储。


5. 找出权限控制代码。


6. 设计Vue3 + uni-app认证方案。


7. 输出迁移方案。


要求：


保持原有业务规则。

不要直接修改代码。


完成后等待确认。


```


---

# 20. 验收标准


完成后：


## 登录


✅ 支持账号登录

✅ Token正常保存

✅ 自动登录正常


---

## 权限


✅ 页面权限正常

✅ 按钮权限正常


---

## 多端


验证：


```
Android

iOS

H5

小程序

```


---

# 当前阶段完成


完成：

✅ 用户认证体系设计


下一阶段：

```
09-storage-cache-design.md

```


下一阶段内容：

数据存储与缓存设计。


包括：

- 本地存储迁移
- SQLite处理
- 缓存策略
- 离线能力
- 数据同步方案

```