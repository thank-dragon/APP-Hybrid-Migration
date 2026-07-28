# API接口迁移规范


# 1. 迁移目标


将旧 APP 网络层迁移至：

```
Vue3

+

TypeScript

+

uni-app request

```


建立统一 API 架构。


目标：

- 接口统一管理
- Token统一处理
- 错误统一处理
- 环境统一配置
- 类型安全


---

# 2. 网络架构设计


新架构：


```
Vue页面


↓

Composable


↓

Service业务层


↓

API接口层


↓

Request请求封装


↓

Backend Server

```


---

# 3. 目录设计


```
src


├── api

│

├── request

│

├── services

│

└── types


```


详细：


```
api


├── auth.ts

├── user.ts

├── order.ts

└── common.ts



services


├── userService.ts

├── orderService.ts


```


---

# 4. Request请求封装


统一入口：

```
src/api/request.ts

```


负责：


- BaseURL
- Header
- Token
- 超时
- 请求日志
- 错误处理


---

# 5. 环境配置


使用：


```
.env.dev

.env.test

.env.prod

```


示例：


```
VITE_API_BASE_URL=https://api.xxx.com

VITE_APP_ENV=production

```


---

# 6. 请求封装规范


统一方法：


```ts
request({

 url:'/user/info',

 method:'GET',

 data:{}

})

```


---

# 7. Token设计


统一管理：


```
登录

↓

获取Token

↓

保存

↓

请求自动携带

↓

刷新

↓

退出清除

```


---

# 8. Token存储


根据平台：


## APP


使用：

```
安全存储

Keychain

Android Keystore

```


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
uni.setStorageSync

```


---

# 9. 请求拦截


请求前：


处理：


```
Token

设备信息

版本号

时间戳

签名

```


示例：


```ts
header={

Authorization:`Bearer ${token}`

}

```


---

# 10. 响应处理


统一处理：


成功：

```
code=200

```


失败：

```
401

403

500

```


---

# 11. 登录接口迁移


旧APP分析：


需要找到：


- 登录接口
- 验证码接口
- Token接口
- 用户信息接口


---

新结构：


```
api/auth.ts


login()

logout()

refreshToken()


```


---

# 12. API类型定义


所有接口必须定义类型。


例如：


```ts
interface UserInfo {

id:number

name:string

token:string

}

```


禁止：


```ts
any

```


---

# 13. 数据模型转换


旧APP：

可能存在：


```
Java Bean

Model

Entity

DTO

```


迁移：


转换为：


```
types


├── user.ts

├── order.ts

└── common.ts

```


---

# 14. 文件上传设计


统一：


```
upload.ts

```


支持：


- 图片
- 视频
- 文件


接口：


```ts
uploadFile(file)

```


---

# 15. 下载设计


统一：


```
download.ts

```


支持：

- PDF
- Excel
- 图片


---

# 16. 请求异常处理


统一处理：


## 网络异常


例如：

```
timeout

network error

```


---

## 登录失效


例如：

```
401

Token expired

```


处理：


```
清除Token

跳转登录

```


---

## 服务异常


例如：

```
500

```


统一提示。


---

# 17. API迁移执行Prompt


Cursor执行时：


```
开始迁移旧APP接口层。


执行步骤：


1. 扫描旧APP所有接口调用。


2. 建立接口清单。


3. 分析请求方式。


4. 分析参数。


5. 分析返回数据。


6. 创建Vue3 API结构。


7. 创建TypeScript类型。


8. 完成接口测试。


要求：


- 不修改旧APP

- API逻辑保持一致

- 所有接口类型化

- 更新progress.md


完成后等待审核。


```


---

# 18. API验收标准


完成后：


## 接口


✅ 所有接口有记录

✅ 参数一致

✅ 返回结构一致


---

## 代码


✅ 无重复请求代码

✅ 类型完整

✅ 错误统一


---

## 多端


验证：


```
H5

Android

iOS

```


---

# 19. 当前阶段完成


完成：

✅ API接口迁移规范


下一阶段：

```
08-user-auth-design.md

```


下一阶段内容：

用户认证体系设计。

包括：

- 登录流程
- Token生命周期
- 多端登录
- 权限体系
- 用户状态管理
- 安全设计

```