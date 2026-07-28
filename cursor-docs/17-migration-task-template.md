# 模块迁移执行任务模板


# 1. 任务说明


当前任务：

迁移指定 APP 模块。


输入：


```
旧APP源码

```


输出：


```
Vue3 + uni-app模块

```


---

# 2. 迁移范围


迁移对象：


```
模块名称：

页面：

接口：

组件：

Native能力：

```


---

# 3. 第一阶段：旧代码分析


Cursor必须先分析：


## 页面


包括：


```
Activity

Fragment

ViewController

UIView

```


分析：

- 页面职责
- 页面流程
- 页面依赖


---

## 数据


分析：


```
Model

Entity

DTO

```


转换：

```
TypeScript interface

```


---

## 接口


分析：


```
请求地址

参数

返回

错误处理

```


---

## 原生能力


分析：


```
相机

定位

扫码

文件

蓝牙

```


---

输出：


```
xxx-analysis.md

```


---

# 4. 第二阶段：迁移设计


创建：


```
xxx-design.md

```


内容：


## 页面设计


旧：

```
Activity

```


新：

```
pages/xxx/index.vue

```


---

## 组件设计


拆分：


```
components

```


---

## 状态设计


设计：

```
Pinia Store

```


---

## API设计


设计：


```
api

service

types

```


---

# 5. 第三阶段：创建目录


标准结构：


```
src/modules/xxx


├── api


├── components


├── pages


├── store


├── types


├── hooks


└── index.ts

```


---

# 6. 第四阶段：页面迁移


页面开发要求：


必须：


```
<script setup lang="ts">


```


---

使用：


```
Composition API


ref

reactive

computed

watch

```


---

禁止：


Vue2：

```
data

methods

computed:{}

```


---

# 7. 第五阶段：组件拆分


页面超过：

```
300行

```


必须评估拆分。


例如：


```
Order.vue


↓

OrderHeader.vue

OrderList.vue

OrderFooter.vue

```


---

# 8. 第六阶段：接口迁移


流程：


```
API

↓

Service

↓

页面调用

```


禁止：


页面：

直接调用request。


---

# 9. 第七阶段：状态管理


需要跨页面共享的数据：

进入：


```
Pinia

```


例如：


```
用户信息

订单状态

业务缓存

```


---

# 10. 第八阶段：Native能力处理


如果页面依赖原生能力：


必须创建：


```
native bridge

```


禁止：

页面直接调用：


```
plus

原生代码

```


---

# 11. 第九阶段：测试


完成后测试：


## 页面


检查：

```
打开

返回

刷新

异常

```


---

## 接口


检查：


```
请求

参数

返回

错误

```


---

## 多端


验证：


```
H5

Android

iOS

小程序

```


---

# 12. 第十阶段：代码检查


Cursor执行：


检查：


```
TypeScript

Vue规范

组件结构

性能

安全

```


输出：

```
xxx-review.md

```


---

# 13. 完成记录


更新：


```
14-progress-management.md

```


记录：


```
模块：

完成时间：

修改文件：

测试结果：

问题：

```


---

# 14. 单模块迁移Prompt


复制给Cursor：


```
开始迁移模块：

【模块名称】。


严格执行：

1. 阅读迁移规范文档。


2. 分析旧APP代码。


3. 输出分析报告。


4. 输出迁移设计。


5. 等待确认。


6. 创建Vue3代码。


7. 完成API迁移。


8. 完成测试。


9. 更新progress.md。


要求：

不要删除旧代码。

不要修改无关模块。

不要一次迁移多个模块。


```


---

# 15. 页面迁移Prompt


```
开始迁移页面：

【页面名称】。


请执行：


1. 分析旧页面生命周期。


2. 分析UI结构。


3. 分析数据来源。


4. 设计Vue页面。


5. 创建组件。


6. 接入API。


7. 测试交互。


8. 输出修改记录。


```


---

# 16. API迁移Prompt


```
开始迁移接口：

【接口名称】。


执行：


1. 查找旧接口。


2. 分析请求参数。


3. 分析返回数据。


4. 创建TS类型。


5. 创建API文件。


6. 创建Service。


7. 完成调用。


8. 测试接口。


```


---

# 17. 当前阶段完成


完成：

✅ Cursor模块迁移任务模板


下一阶段：

```
18-final-migration-checklist.md

```


下一阶段内容：

最终迁移验收清单。

包括：

- 功能验收
- 技术验收
- APP打包验收
- 上线前检查

```