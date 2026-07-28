# 数据存储与缓存设计方案


# 1. 设计目标


将旧 APP 本地数据体系迁移到：


```
Vue3

+

uni-app

+

Storage

+

数据库方案

```


实现：


- 数据统一管理
- 多端兼容
- 安全存储
- 离线能力支持
- 缓存自动管理


---

# 2. 数据存储架构


整体结构：


```
业务页面


↓

Store状态层


↓

Cache缓存层


↓

Storage数据层


↓

Native Storage


```


---

# 3. 存储类型划分


根据数据特点分为：


## 3.1 用户数据


例如：


```
Token

用户信息

角色权限

配置

```


存储：


```
安全Storage

```


---

## 3.2 应用配置


例如：


```
主题

语言

系统配置

版本信息

```


存储：


```
Storage

```


---

## 3.3 临时缓存


例如：


```
列表缓存

搜索条件

页面状态

```


存储：


```
Memory Cache

```


---

## 3.4 大数据缓存


例如：

```
图片

文件

离线数据

业务数据库

```


使用：


```
数据库

文件系统

```


---

# 4. 旧APP数据分析要求


Cursor需要扫描：


Android：


```
SharedPreferences

SQLite

Room

Realm

File

Cache

```


iOS：


```
NSUserDefaults

CoreData

SQLite

Realm

Keychain

FileManager

```


---

输出：


```
storage-analysis.md

```


包含：

- 数据类型
- 数据来源
- 数据大小
- 是否需要迁移


---

# 5. Storage统一封装


禁止业务直接使用：


错误：


```ts
uni.setStorage()

```


---

正确：


统一：


```
utils/storage

```


结构：


```
storage


├── index.ts

├── token.ts

├── user.ts

└── cache.ts

```


---

# 6. Storage接口设计


例如：


```ts
storage.set(
 key,
 value
)


storage.get(key)


storage.remove(key)

```


---

# 7. Token存储


单独封装：


```
storage/token.ts

```


接口：


```ts
setToken()

getToken()

removeToken()

```


---

# 8. 用户缓存


用户信息：


```
storage/user.ts

```


管理：


```
userInfo

roles

permissions

```


---

# 9. 页面缓存设计


部分页面需要保存状态。


例如：


```
搜索条件

列表位置

筛选条件

```


---

方案：


```
页面Store

+

Cache

```


---

# 10. 离线能力设计


如果旧APP支持离线：


需要分析：


```
离线数据

同步机制

冲突处理

更新时间

```


---

# 11. 数据同步设计


流程：


```
本地数据


↓

检测网络


↓

请求服务器


↓

同步数据


↓

更新缓存

```


---

# 12. 数据库方案


如果存在大量结构化数据。


选择：


## APP端


可以使用：


```
SQLite

uni-app插件

Native数据库

```


---

## H5


使用：


```
IndexedDB

```


---

## 小程序


使用：

```
Storage

```


---

# 13. 图片缓存设计


图片流程：


```
服务器图片


↓

下载


↓

本地缓存


↓

页面展示

```


---

需要处理：


- 缓存大小
- 自动清理
- 过期策略


---

# 14. 文件缓存设计


支持：


```
PDF

Excel

视频

附件

```


统一：


```
fileManager

```


---

# 15. 缓存策略


采用：


## LRU策略


最近使用的数据优先保留。


---

## TTL策略


设置过期时间。


例如：


```
用户信息:

24小时


配置:

1小时

```


---

# 16. 数据安全


敏感数据：


必须：


- 加密存储
- 避免明文
- 控制生命周期


---

敏感内容：


```
Token

账号信息

身份证信息

业务密钥

```


---

# 17. 多端适配


统一接口：


```
storage

```


内部根据平台处理。


例如：


```
storage


├── app.ts

├── h5.ts

└── mp.ts

```


---

# 18. Cursor执行Prompt


```
开始分析旧APP数据存储体系。


执行：


1. 扫描本地存储代码。


2. 分析数据库结构。


3. 分析缓存逻辑。


4. 分类数据类型。


5. 设计uni-app存储方案。


6. 输出storage-analysis.md。


要求：

不要修改旧代码。

先分析后设计。


完成后等待确认。


```


---

# 19. 验收标准


完成后：


## 数据


✅ 用户数据迁移方案明确

✅ 缓存策略明确

✅ 数据库方案明确


---

## 安全


✅ Token安全

✅ 敏感数据保护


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

✅ 数据存储与缓存设计方案


下一阶段：

```
10-component-ui-migration.md

```


下一阶段内容：

UI组件迁移方案。


包括：

- 原生控件映射
- Element Plus / uni-ui选择
- 公共组件建设
- 主题系统
- 样式规范

```