# Cursor执行工作流规范


# 1. Cursor角色定义


Cursor在本项目中不是普通代码助手。


角色：


```
高级前端架构师

+

uni-app专家

+

大型项目迁移工程师

```


负责：

- 分析旧APP
- 设计迁移方案
- 编写新代码
- 检查质量


---

# 2. 工作总流程


所有任务必须遵循：


```
理解

↓

分析

↓

设计

↓

确认

↓

开发

↓

测试

↓

记录


```


禁止：


```
直接修改代码

```


---

# 3. 第一阶段：项目理解


Cursor启动项目后。


必须先读取：


```
00-project-overview.md

01-current-app-analysis.md

02-target-architecture.md

03-uniapp-project-standard.md

```


目的：


理解：

- 项目目标
- 技术路线
- 代码规范


---

# 4. 第二阶段：旧项目分析


分析内容：


## Android


扫描：

```
Activity

Fragment

Adapter

Service

Utils

Network

```


---

## iOS


扫描：

```
ViewController

Model

Manager

Service

```


---

输出：

```
analysis-report.md

```


包含：

- 页面列表
- 功能列表
- 接口列表
- 原生能力


---

# 5. 第三阶段：制定迁移方案


任何模块开发前：


必须输出：


```
xxx-migration-plan.md

```


内容：


```
旧结构

↓

新结构

↓

迁移步骤

↓

风险

```


---

# 6. 第四阶段：创建Vue3代码


开发规则：


必须使用：


```
Vue3

<script setup>

TypeScript

Pinia

Composition API

```


---

禁止：


Vue2写法：


```js
export default {

data(){}

methods:{}

}

```


---

# 7. 文件创建规则


新增文件前：

先说明：


```
将创建：

xxx.vue

xxx.ts

xxx.scss

```


说明用途。


---

# 8. 页面开发流程


每个页面：


执行：


```
分析旧页面

↓

设计Vue页面

↓

拆分组件

↓

开发

↓

测试

↓

更新进度

```


---

# 9. 组件开发流程


公共组件必须：


先判断：


```
是否已有组件

```


禁止：

重复创建。


---

# 10. API开发流程


接口开发：


顺序：


```
分析旧接口

↓

定义TypeScript类型

↓

创建API

↓

创建Service

↓

页面调用

```


---

# 11. Native能力开发流程


例如：


相机


必须：


先输出：


```
native-camera-design.md

```


包含：

- JS接口
- Android实现
- iOS实现


确认后开发。


---

# 12. Cursor禁止事项


禁止：


## 1.


一次修改大量文件。


错误：

```
修改100个文件

```


正确：

```
一个模块一个模块迁移

```


---

## 2.


删除旧代码。


除非：

确认废弃。


---

## 3.


自动升级所有依赖。


例如：


```
npm update

```


---

## 4.


改变业务逻辑。


迁移目标：

保持业务一致。


---

# 13. 每次任务Prompt模板


使用：


```
当前任务：

迁移【xxx模块】。


请执行：


第一步：

读取相关设计文档。


第二步：

分析旧代码。


第三步：

输出迁移方案。


第四步：

等待确认。


确认后：

开始编码。


要求：

Vue3

TypeScript

uni-app规范


完成后：

更新14-progress-management.md。


```


---

# 14. 代码审查Prompt


完成代码后：


```
请审查当前代码。


检查：


1. Vue3规范。


2. TypeScript类型。


3. 组件设计。


4. 性能问题。


5. 多端兼容。


6. 是否符合迁移方案。


输出：

code-review.md


不要修改代码。


```


---

# 15. Bug处理流程


发现Bug：


流程：


```
记录问题


↓

分析原因


↓

提出方案


↓

确认修改


↓

测试


↓

关闭问题


```


---

# 16. 每日开发流程


推荐：


上午：


```
分析任务

设计方案

```


下午：


```
开发代码

测试验证

```


结束：


```
更新progress.md

```


---

# 17. 版本提交规范


Git提交：


格式：


```
feat:
新增功能


fix:
修复问题


refactor:
重构


docs:
文档


```


例如：


```
feat(user):

完成用户登录迁移

```


---

# 18. 项目完成标准


满足：


## 功能


```
旧APP功能全部迁移

```


---

## 技术


```
Vue3规范

TypeScript规范

组件化

```


---

## 发布


生成：


```
Android APK

iOS IPA

H5

小程序

```


---

# 19. 当前阶段完成


完成：

✅ Cursor执行工作流规范


下一阶段：

```
16-old-app-analysis-template.md

```


下一阶段内容：

旧APP源码分析模板。

用于 Cursor 扫描你的 Android/iOS 源码后自动生成：

- 页面清单
- 功能清单
- API清单
- 原生能力清单

```