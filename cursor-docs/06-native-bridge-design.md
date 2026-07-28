# Native Bridge 原生能力桥接设计方案


# 1. 设计目标


当前项目从原生 APP 迁移到：

```
Vue3

+

uni-app

+

Android/iOS原生能力

```


需要建立统一 Native Bridge。


目标：

业务代码只关注：

```
调用能力

获取结果

处理业务

```


不关心：

```
Android实现

iOS实现

系统差异

```


---

# 2. 整体架构


架构：


```
Vue3业务层


        |

        |

Native Bridge JS层


        |

        |

uni-app插件层


        |

        |

----------------------------

Android Native     iOS Native


Java/Kotlin        Swift/OC


----------------------------


系统能力


Camera

GPS

Bluetooth

Push

Payment

```


---

# 3. 设计原则


## 3.1 统一入口


所有原生能力：

必须通过：

```
src/native

```


调用。


禁止：


页面直接调用：

```
plus.xxx

uni.xxx

原生API

```


---

## 3.2 能力模块化


每个能力独立。


例如：


```
native


├── camera.ts

├── location.ts

├── bluetooth.ts

├── push.ts

├── payment.ts

└── file.ts

```


---

# 4. Native目录设计


```
src/native


├── index.ts


├── camera.ts


├── location.ts


├── bluetooth.ts


├── push.ts


├── payment.ts


├── scanner.ts


└── file.ts

```


---

# 5. 统一调用规范


示例：


## Camera


Vue业务：


```ts
import { native } from '@/native'


native.camera.open()

```


返回：


```ts
{

url:string,

width:number,

height:number

}

```


---

## Location


调用：


```ts
native.location.get()

```


返回：


```ts
{

longitude:number,

latitude:number,

address:string

}

```


---

## Scanner


调用：


```ts
native.scanner.scan()

```


返回：


```ts
{

code:string

}

```


---

# 6. Camera设计


## 功能


支持：

- 拍照
- 图片选择
- 图片压缩
- 上传


---

## JS接口


```ts
camera.takePhoto()

camera.chooseImage()

camera.compress()

```


---

## Android实现


使用：

```
Camera API

```


处理：

- 权限申请
- 生命周期
- 文件路径


---

## iOS实现


使用：

```
AVFoundation

UIImagePickerController

```


处理：

- 权限
- 相册
- 相机


---

# 7. 定位设计


## JS接口


```ts
native.location.get()

```


---

返回：


```json
{
"latitude":0,
"longitude":0,
"address":""
}
```


---

## Android


支持：

```
GPS

高德定位

百度定位

```


---

## iOS


支持：

```
CoreLocation

```


---

# 8. 蓝牙设计


## JS接口


```ts
native.bluetooth.scan()

native.bluetooth.connect()

native.bluetooth.write()

```


---

支持：

- BLE设备
- 数据读写
- 状态监听


---

# 9. 推送设计


## JS接口


```ts
native.push.register()

native.push.getToken()

```


---

支持：

Android：

```
厂商推送

FCM

```


iOS：

```
APNs

```


---

# 10. 支付设计


统一：


```ts
native.payment.pay()

```


参数：


```ts
{

type:'wechat',

orderId:'xxx'

}

```


支持：

- 微信支付
- 支付宝
- 银行SDK


---

# 11. 文件能力设计


接口：


```ts
native.file.upload()

native.file.download()

native.file.open()

```


支持：

- 图片
- PDF
- Excel
- 视频


---

# 12. 权限管理设计


所有权限统一管理。


包括：


```
camera

location

bluetooth

storage

notification

```


---

接口：


```ts
native.permission.check()

native.permission.request()

```


---

# 13. 平台差异处理


禁止：


业务代码：


```ts
if(ios){

}

if(android){

}

```


---

正确：


Bridge内部处理。


例如：


```
native/location


├── android.ts

├── ios.ts

└── h5.ts

```


---

# 14. H5降级方案


H5环境：

没有原生能力。


需要：

能力检测。


例如：


```ts
if(native.camera.support()){


}else{


使用H5方案


}

```


---

# 15. 错误处理规范


所有Native调用统一返回：


成功：


```json
{

success:true,

data:{}

}

```


失败：


```json
{

success:false,

code:"PERMISSION_DENIED",

message:""

}

```


---

# 16. Cursor开发Native Bridge Prompt


执行时输入：


```
现在开始设计Native Bridge。


要求：


1. 分析旧APP所有原生能力。


2. 建立能力清单。


3. 设计JS调用接口。


4. 设计Android实现。


5. 设计iOS实现。


6. 输出：

06-native-bridge-design.md


禁止：

直接编码。


先完成架构设计。


```


---

# 17. Native Bridge验收标准


必须满足：


✅ Vue业务不依赖原生代码


✅ Android/iOS接口统一


✅ 支持H5降级


✅ 新能力可扩展


✅ 错误统一处理


---

# 18. 当前阶段完成


完成：

✅ Native Bridge设计方案


下一阶段：

```
07-api-migration-standard.md

```


下一阶段内容：

旧APP接口体系迁移规范。


包括：

- 网络层迁移
- Token体系
- 请求封装
- 接口管理
- 数据模型转换
- API验收标准

```