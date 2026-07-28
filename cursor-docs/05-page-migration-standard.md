# 页面迁移规范


# 1. 页面迁移目标


将旧 APP 页面：


Android：

```
Activity

Fragment

Custom View

```


iOS：

```
UIViewController

UIView

SwiftUI View

```


迁移为：


```
Vue3 Page

+

Component

+

Composable

+

Store

```


---

# 2. 页面迁移原则


## 2.1 页面只负责展示


Vue页面职责：


负责：

- 页面布局
- 用户交互
- 生命周期
- 调用业务方法


禁止：

- 大量接口逻辑
- 复杂数据处理
- 原生代码混入


---

# 3. 页面结构规范


标准页面：


```
pages


└── user


    └── index.vue

```


示例：


```vue
<script setup lang="ts">

import { useUser } from '@/modules/user'


const {
    userInfo,
    loadUser
}=useUser()


loadUser()


</script>


<template>

<view>

用户信息

</view>

</template>


<style scoped>


</style>

```


---

# 4. 原生生命周期映射


## Android


Activity：


|Android|Vue3|
|-|-|
|onCreate|setup|
|onStart|onShow|
|onResume|onShow|
|onPause|onHide|
|onDestroy|onUnload|


---

## iOS


ViewController：


|iOS|Vue3|
|-|-|
|viewDidLoad|setup|
|viewWillAppear|onShow|
|viewDidDisappear|onHide|
|deinit|onUnload|


---

# 5. 页面路由设计


uni-app统一使用：


```
pages.json

```


---

页面跳转：


旧：

Android：

```
startActivity()

```


iOS：

```
pushViewController()

```


新：

```
uni.navigateTo()

```


示例：


```ts
uni.navigateTo({

url:'/pages/user/detail'

})

```


---

# 6. 页面参数传递


旧APP：

Intent


```java
putExtra()

```


iOS：

```swift
property

```


迁移：


使用：

```
route参数

+

query参数

```


示例：


```ts
uni.navigateTo({

url:'/pages/detail?id=100'

})

```


获取：


```ts
onLoad((options)=>{

})

```


---

# 7. 页面状态管理


禁止：


多个页面：

自己维护数据。


错误：


```
pageA

保存用户信息


pageB

重新请求用户信息

```


---

正确：


统一：

```
Pinia Store

```


例如：


```
stores/user.ts

```


---

# 8. 页面组件拆分规则


大型页面必须拆分。


例如：


不要：


```
Order.vue

2000行

```


应该：


```
Order.vue


components


├── OrderHeader.vue

├── OrderList.vue

├── OrderItem.vue

└── OrderFooter.vue

```


---

# 9. 页面接口调用规范


禁止：


页面直接：

```ts
uni.request()

```


---

正确：


```
Page

↓

Service

↓

API

↓

Request

```


例如：


```
pages/order


调用


modules/order/api/order.ts

```


---

# 10. 页面数据流设计


标准流程：


```
用户操作


↓

Vue页面


↓

Composable


↓

Store


↓

API


↓

服务器


```


---

# 11. 表单页面迁移规范


旧：

Android：

EditText

iOS：

UITextField


迁移：

uni组件。


例如：

```
input

form

button

```


要求：

统一处理：

- 校验
- 错误提示
- 提交状态


---

# 12. 列表页面迁移规范


旧：

RecyclerView

UITableView


迁移：


```
scroll-view

+

v-for

```


要求：


处理：

- 分页
- 下拉刷新
- 上拉加载
- 空数据


---

# 13. 页面权限控制


页面进入前：

检查权限。


流程：


```
打开页面

↓

权限判断

↓

允许

↓

加载数据


```


---

统一：

```
permission

```


---

# 14. 异常处理


页面必须处理：


```
加载失败

网络异常

权限不足

空数据

登录失效

```


---

# 15. 页面性能规范


要求：


避免：

- 大量watch
- 大量计算
- 超大组件


优化：

- 分页加载
- 懒加载
- 组件拆分


---

# 16. 页面迁移执行Prompt


Cursor执行页面迁移时使用：


```
开始迁移【xxx页面】。


执行步骤：


1. 分析旧Activity/ViewController


2. 分析页面业务流程


3. 输出页面迁移方案


4. 创建Vue3页面


5. 创建相关组件


6. 创建API调用


7. 创建类型定义


8. 测试页面流程


9. 更新迁移进度


要求：

- Vue3 Composition API
- TypeScript
- 不修改旧代码
- 保持业务一致


完成后等待审核。


```


---

# 17. 页面验收标准


完成页面必须满足：


## 功能


✅ 页面正常打开

✅ 数据正常加载

✅ 用户操作正常

✅ 跳转正常


---

## 代码


✅ 无大量业务代码堆积

✅ 类型完整

✅ 组件合理


---

## 多端


验证：

```
H5

Android

iOS

```


---

# 18. 当前阶段完成


完成：

✅ 页面迁移规范


下一阶段：

```
06-native-bridge-design.md

```


下一阶段内容：

原生能力桥接设计。


包括：

- JS调用原生规范
- Android插件设计
- iOS插件设计
- 相机
- 定位
- 蓝牙
- 推送
- 支付
- 文件能力

```