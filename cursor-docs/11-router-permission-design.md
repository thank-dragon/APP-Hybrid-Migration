# 路由与权限体系设计方案


# 1. 设计目标


将旧 APP：

Android：

```
Activity跳转

Fragment导航

Intent参数传递

```


iOS：

```
NavigationController

TabBar

ViewController跳转

```


迁移为：


```
Vue Router

+

uni-app pages.json

+

Permission Guard

```


---

# 2. 路由整体架构


整体流程：


```
用户打开APP


↓

初始化应用


↓

检查登录状态


↓

加载用户权限


↓

生成可访问页面


↓

进入首页


```


---

# 3. 路由目录设计


```
src/router


├── index.ts

├── routes.ts

├── guard.ts

└── permission.ts


```


---

# 4. 页面路由分类


分为：


## 4.1 公共页面


无需登录。


例如：


```
登录

注册

忘记密码

协议页面

```


---

## 4.2 用户页面


需要登录。


例如：


```
个人中心

账号设置

消息

```


---

## 4.3 业务页面


需要权限。


例如：


```
订单管理

审批

业务办理

```


---

# 5. pages.json设计


uni-app页面必须注册。


例如：


```json
{

"pages":[

{

"path":"pages/login/index"

}

]

}

```


---

# 6. 路由跳转规范


禁止：


页面直接拼接路径。


错误：


```ts
uni.navigateTo({

url:'/pages/a'

})

```


---

推荐：


统一封装：


```
utils/router.ts

```


---

示例：


```ts
router.push({

name:'UserDetail',

params:{

id:1

}

})

```


---

# 7. 登录拦截设计


所有受保护页面：

进入前检查：


```
是否登录


↓

Token是否有效


↓

是否有权限


```


---

# 8. 路由守卫


流程：


```
beforeEach


↓

检查Token


↓

检查权限


↓

放行

```


---

# 9. Token失效处理


当接口返回：


```
401

```


执行：


```
清除Token


↓

清除用户信息


↓

跳转登录页


```


---

# 10. 动态路由设计


如果旧APP存在菜单权限：


采用：


```
服务器返回菜单


↓

生成路由


↓

展示页面


```


---

例如：


后台返回：


```json
[
 {

"path":"/order",

"permission":"order:view"

 }

]

```


---

# 11. 页面权限设计


权限模型：


```
用户

↓

角色

↓

权限

↓

页面

```


---

例如：


```
admin


拥有：

user:list

user:add

order:view

```


---

# 12. 按钮权限设计


使用指令：


```html
<button
v-permission="'user:add'"
>

新增

</button>

```


---

# 13. 权限工具设计


目录：


```
permission


├── index.ts

├── role.ts

├── button.ts

```


---

提供：


```ts
hasPermission()

hasRole()

```


---

# 14. TabBar设计


原生：

```
TabLayout

UITabBar

```


迁移：


```
uni-tabbar

```


---

管理：


```
首页

业务

消息

我的

```


---

# 15. 页面跳转参数设计


统一：


query：

适合简单参数。


params：

适合业务对象。


storage：

适合大数据。


---

禁止：

页面之间大量传递对象。


---

# 16. 页面缓存设计


部分页面需要保留状态。


例如：


```
列表页

搜索页

编辑页

```


方案：


```
keep-alive

+

store

```


---

# 17. 多端路由差异


处理：


```
APP

H5

小程序

```


差异必须封装。


禁止：

页面大量：

```
#ifdef APP

#endif

```


---

# 18. 旧APP分析要求


Cursor需要扫描：


Android：

```
Activity

Intent

Fragment

Navigation

```


iOS：

```
ViewController

NavigationController

TabBar

```


输出：


```
router-analysis.md

```


---

# 19. Cursor执行Prompt


```
开始分析旧APP路由体系。


执行：


1. 扫描所有页面入口。


2. 分析页面跳转关系。


3. 分析Tab结构。


4. 分析权限体系。


5. 设计uni-app路由方案。


6. 输出router-analysis.md。


要求：

只分析，不修改代码。


完成后等待确认。


```


---

# 20. 验收标准


## 路由


✅ 页面入口完整

✅ 跳转关系清晰

✅ 参数传递规范


---

## 权限


✅ 登录拦截

✅ 页面权限

✅ 按钮权限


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

✅ 路由与权限体系设计


下一阶段：

```
12-testing-quality-standard.md

```


下一阶段内容：

测试体系设计。


包括：

- 单元测试
- 页面测试
- API测试
- 多端测试
- 自动化测试
- Cursor代码审查流程

```