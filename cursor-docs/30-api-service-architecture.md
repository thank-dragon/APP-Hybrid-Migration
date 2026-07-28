# API服务架构迁移方案


# 1. 设计目标


建立统一接口体系。


要求：


```
统一请求

统一鉴权

统一错误

统一类型

统一日志

```


---

# 2. API目录设计


结构：


```
src


├── api

│

├── request.ts

├── user.ts

├── upload.ts

├── common.ts

└── business.ts


```


---

# 3. Request核心封装


创建：


```
api/request.ts

```


负责：


```
请求发送

Token注入

错误处理

超时处理

日志记录

```


---

# 4. 请求流程


标准流程：


```
页面

↓

Service

↓

API

↓

Request

↓

服务器

```


---

# 5. 禁止方式


禁止：


页面直接：


```typescript
uni.request()

```


例如：


```typescript
onLoad(){

uni.request({

url:"xxx"

})

}

```


---

# 6. 请求实例设计


统一配置：


包括：


```
baseURL

timeout

header

token

```


---

# 7. Token自动注入


请求前：


```
读取Token

↓

添加Authorization

↓

发送请求

```


---

# 8. Token过期处理


服务器返回：


```
401

```


流程：


```
暂停请求

↓

刷新Token

↓

重新发送

```


---

# 9. 错误统一处理


错误类型：


```
网络错误

业务错误

权限错误

服务器错误

```


---

# 10. 返回格式统一


推荐：


```typescript
interface ResponseData<T>{


code:number


message:string


data:T


}

```


---

# 11. API接口定义


示例：


```typescript
export function login(data:LoginParams){

return request<LoginResult>({

url:'/login',

method:'POST',

data

})

}

```


---

# 12. TypeScript类型设计


目录：


```
types


├── api.ts

├── user.ts

└── business.ts

```


---

# 13. 接口类型要求


禁止：


```typescript
any

```


错误：


```typescript
data:any

```


---

正确：


```typescript
data:UserInfo

```


---

# 14. Service业务层


目录：


```
services


├── userService.ts

├── orderService.ts

```


---

职责：


处理：


```
业务组合

数据转换

缓存

```


---

# 15. API与页面关系


页面：


只关注：


```
展示

交互

状态

```


不处理：


```
请求细节

数据转换

```


---

# 16. 上传下载设计


统一：


```
uploadService

downloadService

```


支持：


```
图片

文件

视频

```


---

# 17. 请求缓存


适用于：


```
用户信息

配置

字典

```


流程：


```
请求

↓

缓存

↓

复用

```


---

# 18. 接口取消


页面销毁：


取消：


```
未完成请求

```


避免：


```
内存泄漏

状态错误

```


---

# 19. 接口日志


记录：


```
接口

耗时

状态

错误

```


生产环境：

脱敏。


---

# 20. 多环境配置


配置：


```
.env.dev

.env.test

.env.prod

```


例如：


```
VITE_API_URL

```


---

# 21. API迁移流程


旧接口：


```
Android Retrofit

iOS Alamofire

```


转换：


```
request.ts

api/*.ts

service/*.ts

types/*.ts

```


---

# 22. Cursor分析API Prompt


复制：


```
请分析旧APP接口体系。


检查：


1. 所有接口地址。


2. 请求方式。


3. 参数结构。


4. 返回结构。


5. Token方式。


6. 错误处理。


输出：

api-analysis.md


不要修改代码。


```


---

# 23. Cursor开发API Prompt


```
根据api-analysis.md。


创建Vue3 + TypeScript API架构。


要求：


1. 创建request封装。


2. 创建接口文件。


3. 创建TS类型。


4. 创建Service层。


5. 实现Token处理。


6. 实现错误处理。


完成后更新：

progress.md


```


---

# 24. 验收标准


满足：


```
接口统一

类型完整

错误统一

Token安全

页面无直接请求

```


---

# 当前阶段完成


完成：

✅ API服务架构迁移方案


下一阶段：

```
31-state-management-design.md

```


下一阶段内容：

**Vue3 + Pinia 替代旧 APP 全局状态管理方案。**

包括：

- 用户状态
- 全局配置
- 缓存
- 权限
- 数据共享
- 状态生命周期

```