# 第三方SDK迁移方案


# 1. 迁移目标


保证旧APP能力：


```
继续可用

接口统一

安全可控

多端支持

```


---

# 2. SDK盘点


首先分析旧项目：


Android：


```
Gradle dependencies

libs目录

manifest权限

```


iOS：


```
Podfile

Framework

Package

Info.plist

```


---

# 3. SDK分类


分类：


```
基础能力SDK

业务SDK

数据SDK

硬件SDK

```


---

# 4. SDK迁移清单


建立：


```
sdk-migration-list.xlsx

```


字段：


```
SDK名称

用途

平台

版本

替代方案

负责人

状态

```


---

# 5. 地图SDK迁移


例如：


```
高德地图

百度地图

Google Map

```


分析：


```
定位

地图展示

路线规划

轨迹

```


---

# 6. 地图架构


不要页面直接调用SDK。


设计：


```
MapService

↓

Map Plugin

↓

地图SDK

```


---

# 7. 支付SDK迁移


包括：


```
支付宝

微信支付

Apple Pay

```


---

流程：


```
创建订单

↓

调用支付

↓

支付结果

↓

服务器验证

```


---

# 8. 推送SDK迁移


包括：


```
极光

个推

Firebase

APNs

```


---

设计：


```
PushService

↓

Native Plugin

↓

推送SDK

```


---

# 9. 登录SDK迁移


包括：


```
微信登录

Apple登录

手机号登录

```


---

统一：


```
AuthService

```


---

# 10. 分享SDK迁移


包括：


```
微信分享

QQ分享

微博分享

```


---

统一接口：


```typescript
share({

type:"wechat",

content:"xxx"

})

```


---

# 11. 统计SDK迁移


包括：


```
用户行为

页面访问

事件统计

```


---

统一：


```
AnalyticsService

```


---

# 12. OCR能力迁移


例如：


```
身份证识别

文字识别

扫描

```


设计：


```
OCRService

```


---

# 13. IM通信SDK迁移


包括：


```
聊天

消息

在线状态

```


---

重点处理：


```
长连接

生命周期

断线重连

```


---

# 14. 视频SDK迁移


包括：


```
播放

直播

录制

会议

```


---

注意：


```
内存

硬件编码

权限

```


---

# 15. SDK版本管理


统一记录：


```
SDK名称

版本

更新时间

负责人

风险

```


---

# 16. SDK权限管理


检查：


```
摄像头

麦克风

定位

存储

蓝牙

```


---

# 17. SDK异常处理


统一：


```
错误码

日志

用户提示

恢复方案

```


---

# 18. SDK初始化管理


禁止：


每个页面初始化SDK。


---

统一：


```
app-init.ts

↓

SDKManager

↓

初始化

```


---

# 19. 多端适配策略


判断：


```
APP

H5

小程序

```


调用不同实现。


---

# 20. SDK替代原则


优先：


```
官方uni插件

↓

成熟第三方插件

↓

自研Native插件

```


---

# 21. Cursor SDK分析Prompt


复制：


```
请扫描旧Android/iOS项目第三方SDK。


输出：


1. SDK列表。


2. 使用位置。


3. 权限要求。


4. 替代方案。


5. 迁移风险。


生成：

sdk-analysis.md


不要修改代码。


```


---

# 22. Cursor开发Prompt


```
根据sdk-analysis.md。


设计第三方SDK迁移。


要求：


1. 创建Service层。


2. 创建Native封装。


3. 统一接口。


4. 支持多端。


5. 添加异常处理。


完成后更新progress.md。


```


---

# 23. 验收标准


满足：


```
SDK能力覆盖

接口统一

版本可控

权限完整

多端运行

```


---

# 当前阶段完成


完成：

✅ 第三方SDK迁移方案


下一阶段：

```
35-app-version-upgrade-system.md

```


下一阶段内容：

**APP版本升级体系。**

包括：

- 检测新版本
- 强制升级
- 灰度发布
- 热更新
- 回滚策略

```