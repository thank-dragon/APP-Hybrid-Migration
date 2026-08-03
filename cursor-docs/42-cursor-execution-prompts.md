# Cursor大型APP迁移执行Prompt集合


# 使用说明


本文件用于指导Cursor执行：

原生APP

↓

Vue3 + uni-app


完整迁移流程。


执行原则：


```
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

总结

```



---

# 阶段1 项目启动


Prompt：


```
你现在负责大型APP迁移项目。


请读取：

00-project-overview.md

19-cursor-master-prompt.md

15-cursor-execution-workflow.md


进入架构分析模式。


输出：

项目理解

迁移目标

执行计划

风险列表


禁止修改代码。


```


---

# 阶段2 原APP分析


Prompt：


```
分析old-app目录。


读取：

16-old-app-analysis-template.md


输出：

old-app-analysis.md


包含：


功能模块

页面列表

接口

Native能力

SDK

权限


禁止修改代码。


```


---

# 阶段3 UI分析


Prompt：


```
开始分析旧APP UI。


读取：

41-ui-design-analysis-and-migration.md


分析：


页面布局

颜色

字体

组件

交互


输出：


ui-design-system.md

ui-page-analysis.md

ui-component-inventory.md


禁止开发。


```


---

# 阶段4 UI转换设计


Prompt：


```
根据UI分析结果。


设计Vue3 + uni-app UI方案。


要求：


优先使用：

uni-app官方组件


其次：

uni-ui

uView Plus


输出：

component-replacement-plan.md

page-ui-migration-plan.md


等待确认。


```


---

# 阶段5 架构设计


Prompt：


```
根据：

目标架构文档


设计：

Vue3

TypeScript

Pinia

Router

API


输出：

architecture-design.md


不要开发。


```


---

# 阶段6 创建工程


Prompt：


```
创建uni-app项目。


要求：


Vue3

TypeScript

Pinia

规范目录


配置：

环境

代码规范

请求封装


完成后：

输出初始化报告。


```


---

# 阶段7 公共能力迁移


顺序：


```
API

登录

权限

缓存

组件

```


Prompt：


```
开始迁移公共能力。


保持：

业务逻辑一致。


完成后：

输出迁移报告。


```


---

# 阶段8 UI页面迁移


Prompt：


```
迁移页面：xxx


要求：


根据：

page-ui-migration-plan.md


实现：


Vue3页面

组件

样式

交互


保持：

原APP视觉效果。


完成：

UI验收报告。


```


---

# 阶段9 Native能力


Prompt：


```
分析Native功能。


转换：

JS Bridge

uni插件


支持：

Android

iOS


输出：

native-report.md


```


---

# 阶段10 多端适配


Prompt：


```
检查：

Android

iOS

H5

小程序


解决：

平台差异。


输出：

platform-report.md


```


---

# 阶段11 测试


Prompt：


```
执行测试。


检查：

功能

UI

性能

兼容性


输出：

test-report.md


```


---

# 阶段12 发布


Prompt：


```
准备发布。


检查：

APK

IPA

H5

小程序


输出：

release-report.md


```


---

# 阶段13 最终验收


Prompt：


```
执行最终验收。


检查：

功能

UI

性能

安全

文档


输出：

final-report.md


```


---

# 每次任务结束Prompt


固定发送：


```
请总结本次任务。


输出：

1. 修改文件

2. 完成功能

3. 测试结果

4. 风险

5. 下一步计划


更新：

progress.md


```


---

# Cursor最终工作模式


```
架构师

↓

UI设计师

↓

开发工程师

↓

测试工程师

↓

发布工程师

```


```