# UI组件迁移规范


# 1. 迁移目标


将旧 APP UI体系迁移到：


```
Vue3

+

uni-app

+

TypeScript

+

组件化架构

```


实现：


- Android APP
- iOS APP
- H5
- 小程序


统一 UI 开发。


---

# 2. UI迁移原则


## 2.1 不直接翻译布局代码


禁止：

把：

```
XML布局

UIView代码

```


直接转换成：

```
Vue template

```


原因：

原生布局思想和Web布局思想不同。


---

应该：

重新设计：

```
页面结构

组件拆分

响应式布局

多端适配

```


---

# 3. UI架构设计


整体分层：


```
页面层


↓

业务组件层


↓

通用组件层


↓

基础UI组件层


```


---

# 4. 组件目录设计


```
src/components


├── base

│

│   Button

│   Input

│   Loading


├── layout

│

│   Header

│   Footer

│


├── business

│

│   UserCard

│   OrderCard


└── common

    Empty

    Error

    Dialog

```


---

# 5. 基础组件规范


## Button


替代：

Android:

```
Button

```


iOS:

```
UIButton

```


统一：

```
BaseButton.vue

```


支持：


- 类型
- 尺寸
- loading
- disabled


---

## Input


替代：


Android:

```
EditText

```


iOS:

```
UITextField

```


统一：

```
BaseInput.vue

```


支持：


- 校验
- 清除
- 密码模式


---

# 6. 页面布局迁移


原生：


```
LinearLayout

RelativeLayout

ConstraintLayout

UIView

```


迁移：


```
view

flex

grid

scroll-view

```


---

# 7. 布局规范


推荐：


flex布局。


例如：


```css
.container{

display:flex;

flex-direction:column;

}

```


---

禁止：


大量绝对定位。


除非：

- 动画
- 特殊效果
- 浮层


---

# 8. 列表组件迁移


Android：

```
RecyclerView

```


iOS：

```
UITableView

```


迁移：


```
scroll-view

+

v-for

```


要求：

支持：

- 下拉刷新
- 上拉加载
- 空状态
- 加载状态


---

# 9. 弹窗迁移


Android：

```
Dialog

AlertDialog

```


iOS：

```
UIAlertController

```


迁移：


统一：

```
BaseDialog

```


支持：

- 确认
- 取消
- 自定义内容


---

# 10. 表单组件迁移


旧：

```
Form

TextField

Picker

Switch

```


迁移：


```
Form组件

```


统一处理：


- 校验规则
- 错误提示
- 提交状态


---

# 11. 图片组件设计


统一：

```
BaseImage

```


处理：


- 图片加载
- 占位
- 缓存
- 错误显示


---

# 12. Loading设计


统一：


```
Loading组件

```


场景：


- 页面加载
- 请求加载
- 上传加载


---

# 13. 空状态设计


统一：


```
Empty组件

```


处理：


- 无数据
- 搜索为空
- 网络失败


---

# 14. 主题系统设计


统一管理：


```
主题色

字体

间距

圆角

阴影

```


---

目录：

```
styles


├── variables.scss

├── theme.scss

└── mixins.scss

```


---

# 15. 样式规范


要求：


## 命名


使用：

```
BEM

```


例如：


```css
.user-card__title

```


---

## 单位


uni-app推荐：

```
rpx

```


适配：

- 手机
- 平板


---

# 16. 图标方案


统一：

```
iconfont

+

svg

```


禁止：

大量图片图标。


---

# 17. 动画规范


统一：

```
transition

animation

```


复杂动画：

使用：

```
lottie

```


---

# 18. 原生特殊UI处理


例如：


## 地图页面


不要直接转换。


采用：

```
Native地图组件

+

Vue业务层

```


---

## 视频页面


采用：

```
video组件

+

原生能力

```


---

# 19. UI迁移执行Prompt


Cursor执行：


```
开始迁移【xxx页面UI】。


执行：


1. 分析旧APP布局结构。


2. 分析控件关系。


3. 设计Vue组件结构。


4. 创建公共组件。


5. 实现页面。


6. 适配H5/APP。


7. 验证效果。


要求：

- Vue3 Composition API

- TypeScript

- 组件化

- 不复制原生布局代码


完成后更新迁移记录。


```


---

# 20. UI验收标准


## 页面


✅ 布局一致

✅ 交互一致

✅ 数据一致


---

## 组件


✅ 可复用

✅ 类型完整

✅ 样式统一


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

✅ UI组件迁移规范


下一阶段：

```
11-router-permission-design.md

```


下一阶段内容：

路由与权限体系设计。


包括：

- 页面路由规划
- 动态路由
- 菜单权限
- 按钮权限
- 登录拦截
- 多端路由策略

```