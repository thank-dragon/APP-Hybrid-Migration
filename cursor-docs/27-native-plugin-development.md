# uni-app原生能力插件开发规范


# 1. 设计目标


保证：

旧APP原生能力

↓

Vue3 + uni-app继续使用


支持：


```
Android

iOS

H5

小程序

```


---

# 2. Native架构设计


整体结构：


```
Vue页面


↓

Native Service


↓

JS Bridge


↓

Android Plugin

iOS Plugin


↓

系统能力

```


---

# 3. 统一调用层


目录：


```
src/native


├── index.ts

├── camera.ts

├── location.ts

├── scanner.ts

├── bluetooth.ts

├── push.ts

└── file.ts

```


---

# 4. Native接口规范


所有能力统一返回：


```typescript
interface NativeResult<T>{

 success:boolean

 data?:T

 message?:string

}

```


---

# 5. 调用示例


Vue页面：

```typescript
import {camera} from '@/native'


const result = await camera.takePhoto()

```


禁止：


页面直接调用：


```
plus.camera

原生API

```


---

# 6. Camera相机能力


旧APP：

```
Camera Activity

UIImagePicker

```


迁移：


提供：


```
takePhoto()

chooseImage()

scanImage()

```


返回：


```typescript
{
 path:"",
 width:0,
 height:0
}

```


---

# 7. 定位能力


接口：


```typescript
location.getCurrent()

```


返回：


```typescript
{
 longitude:"",
 latitude:"",
 address:""
}

```


处理：


```
权限申请

用户拒绝

定位失败

```


---

# 8. 扫码能力


接口：


```
scanner.scan()

```


支持：


```
二维码

条形码

```


返回：


```
code

type

```


---

# 9. 蓝牙能力


接口：


```
bluetooth.open()

bluetooth.search()

bluetooth.connect()

bluetooth.send()

bluetooth.close()

```


必须处理：


```
连接失败

断开

超时

权限

```


---

# 10. 推送能力


接口：


```
push.register()

push.onMessage()

push.open()

```


流程：


```
APP启动

↓

注册设备

↓

绑定用户

↓

接收消息

```


---

# 11. 文件能力


接口：


```
file.download()

file.upload()

file.open()

```


支持：


```
图片

PDF

Excel

视频

```


---

# 12. 支付能力


接口：


```
payment.pay()

```


流程：


```
创建订单

↓

调用支付

↓

返回结果

↓

验证订单

```


注意：

最终结果必须以后端验证为准。


---

# 13. 生物识别


包括：


```
指纹

FaceID

```


接口：


```
biometric.verify()

```


---

# 14. Android插件规范


目录：


```
android-plugin


├── camera

├── location

├── bluetooth

```


要求：


```
职责单一

异常明确

日志完整

```


---

# 15. iOS插件规范


目录：


```
ios-plugin


├── Camera

├── Location

├── Bluetooth

```


要求：


```
Swift规范

生命周期正确

权限处理完整

```


---

# 16. 权限管理


所有Native能力：


必须先检查：


```
权限状态

↓

申请权限

↓

执行功能

```


---

# 17. H5兼容方案


H5无法支持：

```
蓝牙

系统文件

深度硬件

```


需要：


降级处理：


```
提示

替代方案

```


---

# 18. 小程序兼容方案


判断：


```
平台

↓

调用对应API

```


例如：


```
微信扫码

微信定位

```


---

# 19. Native Bridge异常处理


统一：


```
try catch

错误码

日志

```


返回：


```typescript
{
success:false,
message:"设备不支持"
}

```


---

# 20. Cursor分析Native Prompt


复制：


```
请扫描旧Android/iOS项目。


找出所有Native能力。


包括：


1. 相机。


2. 定位。


3. 蓝牙。


4. 推送。


5. 文件。


6. 支付。


7. 第三方SDK。


输出：

native-analysis.md


不要修改代码。


```


---

# 21. Cursor开发Native Prompt


```
根据native-analysis.md。


设计uni-app Native Bridge。


要求：


1. Vue层统一调用。


2. Android/iOS分别实现。


3. 支持异常处理。


4. 支持权限管理。


5. 输出接口文档。


完成后更新：

06-native-bridge-design.md


```


---

# 22. 验收标准


满足：


```
旧APP Native能力全部覆盖

接口统一

多端兼容

异常可控

```


---

# 当前阶段完成


完成：

✅ uni-app原生插件开发规范


下一阶段：

```
28-ui-design-migration.md

```


下一阶段内容：

**原生APP UI迁移到 Vue3 + uni-app 的完整方案。**

包括：

- 页面还原
- 样式规范
- 动画迁移
- 自定义组件
- 多端适配

```