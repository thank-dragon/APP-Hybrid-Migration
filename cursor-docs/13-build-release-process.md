# 多端构建与发布流程设计


# 1. 发布目标


项目最终支持：


```
Vue3 + uni-app

        |

        |

--------------------------------

Android

iOS

H5

微信小程序

--------------------------------

```


---

# 2. 发布流程总览


整体流程：


```
开发代码


↓

代码检查


↓

环境配置


↓

构建


↓

测试


↓

打包


↓

发布


```


---

# 3. 环境管理


建立环境：


```
.env.dev

开发环境


.env.test

测试环境


.env.prod

生产环境

```


---

# 4. 环境变量规范


示例：


```env
VITE_APP_ENV=prod


VITE_API_BASE_URL=https://api.xxx.com


VITE_APP_VERSION=1.0.0

```


---

# 5. H5构建流程


## 构建命令


执行：


```
npm run build:h5

```


生成：


```
dist/build/h5

```


---

# 6. H5部署流程


部署：


```
dist目录

↓

服务器

↓

Nginx

↓

CDN

```


---

# 7. H5发布检查


检查：


```
页面访问

接口请求

路由刷新

资源加载

浏览器兼容

```


---

# 8. Android打包流程


## 构建方式


支持：


方式1：

```
HBuilderX云打包

```


方式2：

```
Android Studio

```


---

# 9. Android发布流程


流程：


```
uni-app代码


↓

生成Android工程


↓

Android Studio打开


↓

配置签名


↓

build APK/AAB


↓

测试


↓

发布市场

```


---

# 10. Android签名管理


必须保存：


```
keystore文件

密码

alias

```


禁止：

提交Git。


---

# 11. Android权限配置


检查：


AndroidManifest.xml


包括：


```
Camera

Location

Bluetooth

Storage

Notification

```


---

# 12. iOS打包流程


流程：


```
uni-app代码


↓

生成iOS工程


↓

Xcode打开


↓

配置证书


↓

Archive


↓

Export IPA


```


---

# 13. iOS证书管理


需要：


```
Apple Developer账号


Distribution Certificate


Provisioning Profile


Bundle ID

```


---

# 14. iOS权限配置


检查：

Info.plist


包括：


```
相机权限

定位权限

蓝牙权限

相册权限

麦克风权限

```


---

# 15. 小程序构建流程


构建：


```
npm run build:mp-weixin

```


生成：


```
dist/build/mp-weixin

```


---

# 16. 小程序发布


流程：


```
构建代码


↓

微信开发者工具


↓

上传版本


↓

提交审核


↓

发布

```


---

# 17. 版本管理


统一版本：


```
major.minor.patch


例如：

1.0.0

```


---

# 18. 发布配置管理


目录：


```
config


├── app.config.ts

├── version.ts

└── env.ts

```


---

# 19. CI/CD设计


推荐流程：


```
Git提交


↓

CI触发


↓

代码检查


↓

自动构建


↓

生成安装包


↓

测试环境部署


```


---

# 20. 自动化脚本


例如：


```
scripts


├── build-h5.sh

├── build-android.sh

├── build-ios.sh

└── build-mp.sh

```


---

# 21. Cursor发布执行规范


Cursor执行发布任务时：


```
执行多端构建检查。


检查：


1. 环境配置。


2. 依赖版本。


3. 构建脚本。


4. 平台配置。


5. 发布风险。


输出：

release-check-report.md


不要直接修改发布配置。


等待确认。


```


---

# 22. 发布前检查清单


## H5


✅ 构建成功

✅ 页面正常

✅ HTTPS正常


---

## Android


✅ APK安装

✅ 签名正确

✅ 权限正常


---

## iOS


✅ IPA生成

✅ 证书正确

✅ 真机测试


---

## 小程序


✅ 上传成功

✅ 审核通过


---

# 23. 回滚方案


发布失败：


执行：


```
回滚版本

↓

恢复旧包

↓

分析问题

```


---

# 24. 当前阶段完成


完成：

✅ 多端构建发布流程设计


下一阶段：

```
14-progress-management.md

```


下一阶段内容：

项目进度管理文件。


包括：

- Cursor每日执行记录
- 迁移完成度
- 风险列表
- 问题跟踪
- 里程碑管理

```