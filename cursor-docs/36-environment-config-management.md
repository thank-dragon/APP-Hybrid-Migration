# 多环境配置管理方案


# 1. 设计目标


实现：


```
环境隔离

配置统一

安全管理

自动切换

```


---

# 2. 环境分类


标准：


```
development

test

staging

production

```


---

# 3. 配置文件设计


根目录：


```
.env

.env.development

.env.test

.env.staging

.env.production

```


---

# 4. 配置内容


包含：


```
API地址

环境标识

APP版本

第三方KEY

功能开关

```


---

# 5. 环境变量规范


例如：


```env
VITE_APP_ENV=production

VITE_API_URL=https://api.xxx.com

```


---

# 6. 代码读取方式


统一：


```typescript
const apiUrl =
import.meta.env.VITE_API_URL

```


---

# 7. 禁止硬编码


错误：


```typescript
url:"https://api.xxx.com"

```


---

正确：


```typescript
url:
import.meta.env.VITE_API_URL

```


---

# 8. API环境切换


开发：


```
http://dev-api

```


测试：


```
http://test-api

```


生产：


```
https://api

```


---

# 9. APP环境标识


增加：


```typescript
config/env.ts

```


例如：


```typescript
export const ENV={
name:"production"
}

```


---

# 10. 第三方配置管理


包括：


```
地图Key

支付Key

推送Key

统计Key

```


---

禁止：


直接写代码。


---

# 11. 敏感信息管理


禁止提交：


```
密码

证书

私钥

Secret

```


---

使用：


```
CI变量

服务器配置

安全存储

```


---

# 12. 功能开关设计


支持：


```
feature flag

```


例如：


```typescript
enableNewHome:true

```


---

用途：


```
灰度功能

AB测试

紧急关闭

```


---

# 13. 多环境构建


命令：


开发：


```
npm run dev

```


测试：


```
npm run build:test

```


生产：


```
npm run build:prod

```


---

# 14. APP打包环境


Android：


区分：


```
debug

release

```


---

iOS：


区分：


```
Development

Distribution

```


---

# 15. 环境检查


APP启动时：


检查：


```
当前环境

接口地址

版本

```


---

# 16. 配置错误保护


例如：


生产环境禁止：


```
debug日志

测试接口

测试账号

```


---

# 17. 配置版本管理


配置变化：


记录：


```
修改时间

修改人

原因

影响

```


---

# 18. Cursor环境分析Prompt


复制：


```
请分析旧APP环境配置。


检查：


1. API地址。


2. 测试环境。


3. 生产环境。


4. 第三方配置。


5. 密钥管理。


输出：

environment-analysis.md


不要修改代码。


```


---

# 19. Cursor开发Prompt


```
根据environment-analysis.md。


建立Vue3 + uni-app环境管理。


要求：


1. 创建.env体系。


2. 创建环境配置模块。


3. 支持多环境构建。


4. 隔离敏感配置。


5. 添加环境检查。


完成后更新progress.md。


```


---

# 20. 验收标准


满足：


```
环境隔离

配置安全

构建正确

发布可靠

```


---

# 当前阶段完成


完成：

✅ 多环境配置管理方案


下一阶段：

```
37-test-automation-system.md

```


下一阶段内容：

**自动化测试体系设计。**

包括：

- 单元测试
- 组件测试
- UI测试
- 真机测试
- 回归测试
- 发布前自动验证

```