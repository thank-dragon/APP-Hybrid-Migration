# 路由与权限迁移设计方案


# 1. 迁移目标


将旧APP：


```
Activity跳转

ViewController跳转

权限判断

菜单控制

```


迁移为：


```
Vue Router

uni-app pages

Pinia权限管理

权限指令

```


---

# 2. 路由架构设计


目录：


```
router


├── index.ts

├── routes.ts

├── guard.ts

└── permission.ts


```


---

# 3. 页面路由规范


页面：


```
pages/login/index.vue

pages/home/index.vue

pages/user/index.vue

```


---

# 4. 页面分类


分为：


## 公共页面


无需登录：


```
登录

注册

帮助

```


---

## 私有页面


需要登录：


```
首页

业务页面

个人中心

```


---

# 5. 登录流程设计


流程：


```
打开APP


↓

检查Token


↓

有效

进入首页


↓

无效

进入登录


```


---

# 6. Token管理


创建：


```
stores/user.ts

```


保存：


```
token

userInfo

roles

permissions

```


---

# 7. 登录状态检查


启动：


```
App.vue

↓

检查用户状态

↓

初始化权限

```


---

# 8. 路由守卫


统一处理：


```
进入页面

↓

判断登录

↓

判断权限

↓

允许进入

```


---

# 9. 权限模型


推荐RBAC：


```
User

↓

Role

↓

Permission

↓

Resource

```


---

# 10. 用户权限数据


示例：


```json
{
"userId":"001",

"roles":[
"admin"
],

"permissions":[
"user:add",
"user:delete"
]

}

```


---

# 11. 动态菜单


流程：


```
登录成功

↓

获取菜单接口

↓

生成页面菜单

↓

展示

```


---

# 12. 按钮权限


例如：


新增按钮：


```
user:add

```


删除按钮：


```
user:delete

```


---

# 13. 权限指令设计


例如：


```html
<button v-permission="'user:add'">

新增

</button>

```


---

# 14. 权限工具


创建：


```
utils/permission.ts

```


提供：


```
hasPermission()

hasRole()

```


---

# 15. 数据权限


例如：


不同用户：

看到不同数据。


控制位置：


```
后端控制

+

前端展示

```


---

# 16. 页面访问异常


处理：


无权限：


```
跳转403页面

提示用户

```


---

# 17. 登录退出流程


退出：


```
清除Token

↓

清除用户信息

↓

清除权限

↓

跳转登录

```


---

# 18. 自动登录


支持：


```
APP启动自动登录

```


流程：


```
读取Token

↓

刷新Token

↓

进入系统

```


---

# 19. 多端路由差异


处理：


```
APP

H5

小程序

```


不同入口。


---

# 20. 深链接支持


APP支持：


例如：


```
点击消息

↓

打开指定页面

```


---

# 21. 路由缓存


对于：

```
列表页

详情页

编辑页

```


根据业务选择：


```
缓存

销毁

```


---

# 22. Cursor分析Prompt


复制：


```
请分析旧APP路由和权限体系。


检查：


1. 页面跳转关系。


2. 登录流程。


3. Token处理。


4. 角色权限。


5. 菜单权限。


6. 按钮权限。


输出：

router-permission-analysis.md


不要修改代码。


```


---

# 23. Cursor开发Prompt


```
根据分析结果。


实现Vue3 + uni-app权限体系。


要求：


1. 创建Router。


2. 创建登录状态管理。


3. 创建权限Store。


4. 实现路由守卫。


5. 实现按钮权限。


6. 支持多端。


完成后更新：

14-progress-management.md


```


---

# 24. 验收标准


满足：


```
用户可登录

Token正常

权限准确

页面安全

按钮正确

```


---

# 当前阶段完成


完成：

✅ 路由与权限迁移方案


下一阶段：

```
30-api-service-architecture.md

```


下一阶段内容：

**大型 APP 接口层迁移设计。**

包括：

- request封装
- Token处理
- 接口分层
- TS类型生成
- 错误处理
- 请求缓存

```