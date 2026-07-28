# 旧APP源码分析模板


# 1. 分析目标


当前任务：

分析旧 APP 源码。


旧技术：

```
Android

Java/Kotlin


iOS

Swift/Objective-C

```


目标：

生成：

```
Vue3 + uni-app迁移分析报告

```


---

# 2. 分析原则


## 2.1 只分析，不修改


当前阶段禁止：


```
修改旧代码

重构旧代码

删除文件

```


---

## 2.2 完整扫描


必须覆盖：


```
页面

组件

接口

数据

缓存

原生能力

第三方SDK

```


---

# 3. 项目结构分析


输出：


文件：

```
project-structure-analysis.md

```


内容：


## Android


分析：


```
app目录

module

gradle配置

manifest

resource

```


---

## iOS


分析：


```
Project

Target

Pod

Framework

Info.plist

```


---

# 4. 页面清单分析


输出：


```
page-list.md

```


格式：


|编号|页面|类型|入口|迁移状态|
|-|-|-|-|-|
|1|登录页|Activity|启动页|未开始|


---

# 5. 页面关系分析


生成：


```
page-flow.md

```


内容：


例如：


```
启动页

↓

登录页

↓

首页

↓

业务列表

↓

详情页

```


---

# 6. 功能模块拆分


输出：


```
module-list.md

```


分类：


## 基础模块


```
登录

用户

权限

配置

```


---

## 业务模块


```
订单

审批

查询

统计

```


---

## 特殊模块


```
地图

扫码

蓝牙

支付

```


---

# 7. API接口分析


输出：


```
api-list.md

```


记录：


|接口|地址|方法|用途|
|-|-|-|-|


---

分析：


- 请求参数
- 返回结构
- Token方式
- 错误处理


---

# 8. 数据存储分析


输出：


```
storage-analysis.md

```


分析：


Android：

```
SharedPreferences

SQLite

Room

File

```


iOS：

```
NSUserDefaults

CoreData

SQLite

Keychain

```


---

# 9. Native能力分析


输出：


```
native-capability-analysis.md

```


统计：


|能力|使用位置|替代方案|
|-|-|-|
|相机|拍照页面|uni插件/native|
|定位|地图|Native Bridge|


---

# 10. 第三方SDK分析


输出：


```
sdk-analysis.md

```


包括：


```
地图SDK

支付SDK

推送SDK

统计SDK

IM SDK

```


---

# 11. 配置分析


分析：


```
环境配置

服务器地址

App版本

权限配置

```


输出：


```
config-analysis.md

```


---

# 12. 代码复杂度分析


识别：


高风险区域：


例如：


```
核心业务流程

复杂算法

大量原生交互

```


输出：


```
risk-analysis.md

```


---

# 13. 迁移优先级评估


每个模块评级：


## P0


必须优先：

```
登录

首页

核心业务

```


---

## P1


重要：


```
用户

消息

设置

```


---

## P2


辅助：


```
帮助

关于

其他页面

```


---

## P3


特殊：


```
原生SDK

复杂功能

```


---

# 14. 分析报告目录


最终生成：


```
analysis-report


├── project.md

├── page-list.md

├── page-flow.md

├── module-list.md

├── api-list.md

├── storage.md

├── native.md

├── sdk.md

├── risk.md

└── migration-priority.md

```


---

# 15. Cursor执行Prompt


复制给Cursor：


```
现在开始分析旧APP源码。


目标：

为Vue3 + uni-app迁移做准备。


请严格执行：


1. 不修改任何旧代码。


2. 扫描完整项目结构。


3. 输出页面清单。


4. 输出功能模块。


5. 输出API列表。


6. 输出本地存储分析。


7. 输出Native能力列表。


8. 输出第三方SDK列表。


9. 输出迁移风险。


10. 输出迁移优先级。


所有分析结果保存到：

analysis-report目录。


完成后等待下一步指令。


```


---

# 16. 分析完成标准


必须拥有：


```
页面清单

功能清单

接口清单

数据清单

Native清单

风险清单

迁移顺序

```


---

# 当前阶段完成


完成：

✅ 旧APP源码分析模板


下一阶段：

```
17-migration-task-template.md

```


下一阶段内容：

Cursor真正执行迁移任务模板。

包括：

- 创建Vue页面
- 创建组件
- 创建API
- 创建Store
- 测试
- 提交记录

```