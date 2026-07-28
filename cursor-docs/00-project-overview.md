# 原生 APP → Vue3 + uni-app 跨端迁移项目总览


## 1. 项目背景

当前项目为已有 Android / iOS 原生 APP。

随着业务发展，需要将原有原生 APP 逐步迁移为：

- Vue3
- TypeScript
- uni-app

实现一套业务代码，多端运行。


最终支持：

- Android APK
- iOS IPA
- H5
- 微信小程序


---

# 2. 项目目标


## 2.1 技术目标

建立新的跨端应用架构：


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
+
Native Bridge
```


最终输出：


```
                Vue3业务代码

                      |

                 uni-app运行环境

                      |

------------------------------------------------

 Android          iOS          H5          小程序

 APK              IPA          Web         MP

```


---

# 3. 改造原则


## 3.1 渐进式迁移原则


本项目禁止一次性重写。


采用：

```
旧APP

↓

源码分析

↓

架构设计

↓

新项目搭建

↓

公共能力迁移

↓

业务模块迁移

↓

原生能力接入

↓

多端发布

```


---

## 3.2 业务一致原则


迁移过程中必须保证：

- 原有业务逻辑一致
- 接口调用一致
- 用户流程一致
- 数据流程一致


禁止：

- 随意修改业务规则
- 删除已有功能
- 为迁移方便降低功能


---

## 3.3 原生能力保留原则


不是所有功能都转换为 H5。


以下能力允许继续使用原生能力：


- 相机
- 定位
- 蓝牙
- NFC
- 推送
- 支付
- 生物识别
- 音视频
- 后台任务
- 系统权限


通过 Native Bridge 方式调用。


---

# 4. 技术路线


## 4.1 前端技术


采用：

```
Vue3

TypeScript

Composition API

Vite

uni-app

Pinia

```


---

## 4.2 多端输出


### Android

输出：

```
APK

AAB
```


支持：

- Android市场
- 企业分发


---

### iOS

输出：

```
IPA
```


支持：

- TestFlight
- App Store


---

### H5

输出：

```
Web应用
```


部署：

- Nginx
- CDN
- Web服务器


---

### 小程序

支持：

- 微信小程序
- 支付宝小程序（后续扩展）


---

# 5. 项目目录规划


```
APP-Hybrid-Migration


├── cursor-docs

│       项目迁移文档


├── old-app

│       原Android/iOS源码

│       只读


├── new-app

│       Vue3 + uni-app新项目


└── test

        测试相关文件

```


---

# 6. Cursor角色定义


Cursor在本项目中的角色：


## 角色1：移动端架构师

负责：

- 原APP源码分析
- 技术方案设计
- 架构规划


---

## 角色2：Vue3架构师

负责：

- Vue3代码设计
- TypeScript规范
- uni-app架构


---

## 角色3：迁移工程师

负责：

- 页面迁移
- 业务迁移
- API迁移


---

## 角色4：代码审查工程师

负责：

- 代码质量检查
- 风险检查
- 提供优化建议


---

# 7. Cursor执行规则


Cursor执行任何任务必须遵守：


```
分析

↓

输出方案

↓

等待确认

↓

执行修改

↓

测试

↓

更新文档

```


---

## 禁止行为


禁止：

1. 未分析直接修改代码

2. 大范围重构

3. 删除旧APP代码

4. 修改业务逻辑

5. 跳过测试

6. 一次迁移全部模块


---

# 8. 项目迁移阶段


## Phase 0

原APP源码分析


输出：

```
01-current-app-analysis.md
```


---

## Phase 1

目标架构设计


输出：

```
02-target-architecture.md
```


---

## Phase 2

创建 Vue3 + uni-app 基础工程


包含：

- 工程初始化
- 目录规范
- 环境配置
- 基础组件


---

## Phase 3

公共能力迁移


包括：

- 网络请求
- 登录
- Token
- 用户信息
- 权限
- 工具类


---

## Phase 4

业务模块迁移


按照模块：


```
首页

用户

订单

消息

设置

其他业务模块

```


逐步迁移。


---

## Phase 5

Native Bridge建设


统一封装：


```
native.camera()

native.location()

native.bluetooth()

native.push()

native.payment()

```


---

## Phase 6

多端测试发布


检查：

- Android
- iOS
- H5
- 小程序


---

# 9. 文档维护规则


所有迁移过程必须维护：


```
cursor-docs/14-progress.md
```


记录：


- 日期
- 完成内容
- 修改文件
- 测试结果
- 风险
- 下一步计划


---

# 10. 当前项目状态


当前阶段：

```
Phase 0

原APP源码分析阶段
```


下一步执行：

创建：

```
01-current-app-analysis.md
```


用于指导 Cursor 分析旧 APP 源码。


---

# 文件状态


完成：

✅ 项目总览文档


下一文件：

01-current-app-analysis.md