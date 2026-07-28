# APP UI迁移设计规范


# 1. UI迁移目标


保持：


```
布局一致

交互一致

视觉一致

体验一致

```


支持：


```
Android

iOS

H5

小程序

```


---

# 2. UI迁移流程


每个页面执行：


```
旧页面分析

↓

UI结构拆分

↓

组件设计

↓

Vue页面开发

↓

视觉对比

↓

优化调整

```


---

# 3. 页面分析


分析旧页面：


包括：


```
布局层级

控件类型

交互行为

动画效果

数据展示

```


输出：


```
xxx-ui-analysis.md

```


---

# 4. 页面结构转换


旧APP：


Android:


```
Activity

ViewGroup

View

```


转换：


Vue：


```
Page

Component

Element

```


---

iOS:


```
ViewController

UIView

```


转换：


```
.vue

components

```


---

# 5. 页面目录规范


页面：


```
pages/user/index.vue

```


组件：


```
components/UserCard.vue

```


---

# 6. UI组件拆分原则


页面超过：


```
300行

```


需要拆分。


例如：


原页面：

```
OrderPage

```


拆分：


```
OrderHeader

OrderList

OrderItem

OrderFooter

```


---

# 7. 基础组件建设


建立：


```
components/base

```


包含：


```
Button

Input

Dialog

Loading

Empty

```


---

# 8. 业务组件建设


例如：


```
components/business


UserAvatar

OrderCard

TaskPanel

```


---

# 9. 样式体系


统一：


```
styles


├── variable.scss

├── reset.scss

├── mixin.scss

└── theme.scss

```


---

# 10. 尺寸规范


统一单位：


推荐：


```
rpx

px

```


规则：


移动端：

```
rpx优先

```


固定尺寸：


```
px

```


---

# 11. 响应式设计


适配：


```
手机

平板

H5

```


使用：


```
flex

grid

媒体查询

```


---

# 12. 字体迁移


分析旧APP：


```
字体

大小

粗细

颜色

```


统一配置：


```
styles/font.scss

```


---

# 13. 图片资源迁移


整理：


```
assets/images

```


规则：


```
压缩

命名规范

分类管理

```


---

# 14. 图标迁移


推荐：


```
iconfont

SVG

```


避免：


大量图片图标。


---

# 15. 动画迁移


旧：


```
Android Animation

iOS Animation

```


转换：


```
CSS Animation

Vue Transition

```


---

# 16. 页面生命周期迁移


Android:


```
onCreate

onResume

onDestroy

```


Vue:


```
onMounted

onShow

onHide

onUnmounted

```


---

# 17. 手势处理


包括：


```
滑动

拖拽

长按

下拉刷新

```


需要统一封装。


---

# 18. 弹窗规范


禁止：


每个页面自己写弹窗。


统一：


```
BaseDialog

```


---

# 19. 表单规范


统一：


```
验证规则

错误提示

加载状态

提交状态

```


---

# 20. 列表页面规范


大型列表：


必须考虑：


```
分页

加载状态

空数据

错误状态

刷新

```


---

# 21. UI视觉验证


采用：


```
旧APP截图

↓

新APP截图

↓

对比调整

```


检查：


```
间距

颜色

字体

位置

```


---

# 22. Cursor UI分析Prompt


复制：


```
请分析旧APP页面UI。


输出：


1. 页面结构。


2. 控件列表。


3. 样式信息。


4. 交互行为。


5. Vue3组件设计方案。


生成：

xxx-ui-analysis.md


不要写代码。


```


---

# 23. Cursor开发Prompt


```
根据UI分析文档。


迁移页面：

xxx


要求：


1. Vue3。


2. TypeScript。


3. 组件拆分。


4. 样式独立。


5. 支持多端。


完成后输出：

ui-review.md


```


---

# 24. 验收标准


满足：


```
视觉高度一致

布局稳定

多端正常

组件可复用

```


---

# 当前阶段完成


完成：

✅ APP UI迁移规范


下一阶段：

```
29-routing-permission-migration.md

```


下一阶段内容：

**原生APP路由、登录状态、权限体系迁移方案。**

包括：

- 页面跳转
- 登录拦截
- 菜单权限
- 按钮权限
- 动态路由

```