# 原生APP UI设计分析与uni-app迁移方案


# 1. 文档目标


本文件用于指导 Cursor 完成：

原生 Android/iOS APP

↓

Vue3 + uni-app


的 UI视觉迁移。


目标：

不仅迁移业务功能。

同时保证：

- 页面结构一致
- 视觉体验一致
- 交互体验一致
- 多端适配合理


---

# 2. UI迁移原则


## 原则1：先分析后开发


禁止：

直接根据功能重新设计页面。


必须：

```
旧页面分析

↓

UI设计分析

↓

组件方案设计

↓

开发实现

```


---

# 3. UI分析范围


Cursor必须分析：


## 3.1 页面结构


包括：


```
页面层级

布局结构

区域划分

元素排列

```


例如：


```
首页

├── 顶部导航

├── Banner

├── 功能入口

├── 数据区域

└── 底部Tab

```


---

## 3.2 视觉设计


分析：


```
主题色

辅助色

背景色

字体

字号

字重

圆角

阴影

间距

```


输出：

```
ui-design-system.md

```


---

## 3.3 组件分析


识别：


```
Button

Input

Form

List

Card

Popup

Tab

Navbar

Loading

Empty

```


建立组件清单。


---

# 4. UI组件转换规则


组件选择优先级：


## 第一优先


uni-app官方组件


例如：

```
button

input

scroll-view

swiper

image

```



---

## 第二优先


uni-ui


适合：

```
基础组件

列表

表单

导航

```



---

## 第三优先


uView Plus


适合：

```
复杂业务组件

高级表单

弹窗

```



---

## 第四优先


自定义组件


只有以下情况：

```
没有合适组件

特殊业务UI

高度定制

```


---

# 5. UI迁移流程


## Step1 页面截图分析


获取：

```
旧APP页面截图

```


分析：

```
页面结构

组件

样式

交互

```


---

## Step2 输出UI设计文档


生成：


```
ui-page-analysis.md

```


内容：

```
页面名称

页面用途

布局

组件

样式

交互

```


---

## Step3 输出uni-app方案


生成：


```
page-ui-migration-plan.md

```


内容：


```
旧组件

↓

uni-app组件

↓

实现方式

↓

样式方案

```


---

# 6. 页面迁移要求


每个页面必须：


保持：


```
布局一致

颜色一致

交互一致

```


优化：

```
响应式

多端适配

性能

```


---

# 7. CSS规范


统一：


```
变量管理


例如：

--primary-color

--text-color

--border-radius

--spacing


```


禁止：

大量散落：

```
#1890ff

12px

14px

```


---

# 8. 图片资源迁移


分析：


```
图片

icon

svg

字体

动画

```


转换：

```
static目录

assets目录

```


---

# 9. 动画迁移


分析：


```
页面进入

按钮点击

列表加载

弹窗

```


转换：

使用：

```
Vue Transition

CSS Animation

uni-app动画API

```


---

# 10. UI验收标准


页面完成后：

必须检查：


```
布局

颜色

字体

间距

图片

交互

动画

```


输出：


```
ui-review-report.md

```


---

# 11. Cursor执行Prompt


复制：


```
你现在负责APP UI迁移。


目标：

将原生APP UI转换为Vue3 + uni-app实现。


要求：

先分析。

不要直接开发。


读取：

cursor-docs/41-ui-design-analysis-and-migration.md


分析：

旧APP页面。


输出：

1. UI设计规范

2. 页面结构分析

3. 组件清单

4. uni-app组件替换方案


禁止：

修改代码。


等待确认。


```


---

# 完成标准


达到：

```
业务一致

UI一致

交互一致

多端兼容

```


```