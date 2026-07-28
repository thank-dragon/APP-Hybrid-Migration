# 原生 APP 源码分析执行方案


## 1. 分析阶段说明


当前阶段属于：

```
Phase 0

旧 APP 源码分析阶段
```


目标：

全面分析现有 Android / iOS APP。


输出：

- 技术架构分析
- 页面清单
- 业务模块分析
- API分析
- 数据分析
- 原生能力分析
- 第三方SDK分析
- 迁移风险分析


当前阶段：

禁止修改任何源码。


---

# 2. Cursor工作角色


你现在作为：

## 移动端架构分析负责人


你的职责：


- Android架构分析
- iOS架构分析
- APP模块分析
- 业务流程分析
- 跨端迁移评估


同时具备：

- Vue3架构经验
- uni-app迁移经验
- Hybrid APP设计经验


---

# 3. 执行规则


分析过程中必须遵守：


## 禁止操作


禁止：

```
修改旧APP代码

删除文件

升级依赖

重构代码

移动文件

自动修复问题

```


---

## 必须操作


必须：

```
读取源码

分析结构

记录结果

生成文档

提出建议

```


---

# 4. 项目目录扫描


首先扫描整个项目。


分析：


## Android


检查：


```
app/

build.gradle

settings.gradle

gradle.properties

AndroidManifest.xml

src/main/

```


分析：


- 开发语言
- Gradle版本
- Android SDK版本
- 最低支持版本
- 架构模式
- 模块数量



---

## iOS


检查：


```
.xcodeproj

.xcworkspace

Podfile

Info.plist

Sources

```


分析：


- Swift版本
- Objective-C使用情况
- Xcode配置
- CocoaPods依赖
- Framework


---

# 5. 技术栈分析


输出：


## Android技术栈


分析：

```
语言：

Java / Kotlin


架构：

MVC

MVP

MVVM


UI：

XML

Jetpack Compose


网络：

Retrofit

OkHttp

其他


数据库：

SQLite

Room

Realm

```


---

## iOS技术栈


分析：


```
语言：

Swift

Objective-C


架构：

MVC

MVVM

VIPER


网络：

URLSession

Alamofire


数据库：

CoreData

SQLite

Realm

```


---

# 6. APP模块分析


识别所有业务模块。


例如：


```
登录模块

首页模块

用户模块

订单模块

消息模块

支付模块

设置模块

```


输出：


|模块|功能|页面数量|复杂度|
|-|-|-|-|
|用户|用户信息|5|中|
|订单|订单管理|8|高|


---

# 7. 页面分析


扫描所有页面。


建立页面清单。


输出格式：


|编号|模块|页面名称|文件位置|功能|
|-|-|-|-|-|
|1|登录|登录页|xxx|用户登录|
|2|首页|首页|xxx|业务入口|


分析：

- 页面入口
- 页面跳转关系
- 页面依赖


---

# 8. 页面迁移评估


每个页面评估：


|页面|迁移方式|说明|
|-|-|-|
|首页|uni-app重写|普通业务页面|
|扫码|Native插件|依赖相机|
|地图|混合方案|依赖定位|


迁移类型：


```
A:

纯Vue3迁移


B:

uni-app + 插件


C:

保留原生


D:

重新设计

```


---

# 9. 原生能力分析


重点扫描：


## 硬件能力


包括：

```
相机

扫码

定位

蓝牙

NFC

传感器

麦克风

```


---

## 系统能力


包括：

```
推送

通知

后台运行

文件访问

权限管理

生物识别

```


---

## 商业能力


包括：

```
支付

登录SDK

地图SDK

第三方登录

统计SDK

```


---

输出：


|能力|当前实现|依赖|迁移方案|
|-|-|-|-|
|扫码|原生Camera|SDK|uni.scanCode|
|定位|地图SDK|高德|插件方案|


---

# 10. 网络层分析


查找：


```
API地址

请求封装

网络工具类

Token处理

Header处理

加密逻辑

```


分析：


## API结构


输出：


```
用户接口

订单接口

消息接口

系统接口

```


---

## 登录体系


分析：


```
账号密码

Token

RefreshToken

设备绑定

验证码

单点登录

```


---

# 11. 数据层分析


扫描：


Android：

```
SharedPreferences

SQLite

Room

数据库文件

```


iOS：

```
UserDefaults

CoreData

SQLite

Keychain

```


分析：


- 存储内容
- 数据结构
- 是否需要迁移


---

# 12. 第三方SDK分析


扫描：


包括：

```
地图SDK

支付SDK

推送SDK

登录SDK

统计SDK

IM SDK

音视频SDK

```


输出：


|SDK|用途|替代方案|
|-|-|-|
|高德地图|地图|uni插件|
|极光推送|推送|uni推送|


---

# 13. 生成分析报告


完成分析后生成：


文件：


```
cursor-docs/app-analysis-report.md
```


内容必须包含：


```
1. 项目概览

2. 技术栈

3. 项目结构

4. 页面列表

5. 业务模块

6. API体系

7. 数据体系

8. 原生能力

9. 第三方SDK

10. 迁移建议

11. 风险列表

12. 迁移优先级

```


---

# 14. 分析完成标准


满足以下条件：

✅ Android分析完成

✅ iOS分析完成

✅ 页面清单完成

✅ 模块清单完成

✅ API分析完成

✅ 原生能力清单完成

✅ SDK清单完成

✅ 输出迁移建议


---

# 15. 完成后停止


分析完成后：

不要继续迁移。


等待下一步指令。


下一阶段：

```
02-target-architecture.md

目标架构设计阶段

```
