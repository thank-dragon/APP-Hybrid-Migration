# Vue3 + Pinia状态管理设计方案


# 1. 设计目标


替代旧APP中的：


```
Android Singleton

iOS Manager

Global Variable

NSUserDefaults

SharedPreferences

```


统一迁移到：


```
Vue3

+

Pinia

+

Storage

```


---

# 2. 状态分类


所有状态分为：


```
用户状态

应用状态

业务状态

缓存状态

临时状态

```


---

# 3. Store目录设计


目录：


```
src/stores


├── index.ts

├── user.ts

├── app.ts

├── permission.ts

├── cache.ts

└── setting.ts

```


---

# 4. User Store设计


负责：


```
用户信息

Token

登录状态

角色

权限

```


示例：


```typescript
interface UserState {

token:string

userInfo?:UserInfo

roles:string[]

permissions:string[]

}

```


---

# 5. 登录状态管理


流程：


```
登录成功

↓

保存Token

↓

保存用户信息

↓

保存权限

↓

进入系统

```


---

# 6. Token持久化


Pinia：

负责运行状态。


Storage：

负责持久化。


结构：


```
Pinia

↓

uniStorage

```


---

# 7. App Store设计


管理：


```
APP配置

设备信息

网络状态

主题

语言

```


例如：


```typescript
interface AppState{

version:string

network:boolean

theme:string

}

```


---

# 8. Permission Store


管理：


```
角色

菜单

按钮权限

```


例如：


```typescript
permissions:[

"user:add",

"user:delete"

]

```


---

# 9. Cache Store


管理：


```
接口缓存

页面缓存

业务缓存

```


---

# 10. Setting Store


管理：


```
用户设置

字体大小

主题模式

通知开关

```


---

# 11. Store调用规范


页面：


允许：


```typescript
const userStore=useUserStore()

```


禁止：


页面直接修改Storage。


---

# 12. 数据修改规范


错误：


```typescript
userStore.token="xxx"

```


推荐：


```typescript
userStore.setToken()

```


---

# 13. Action设计


业务动作统一封装。


例如：


```typescript
login()

logout()

refreshToken()

```


---

# 14. 状态刷新机制


例如：

用户信息变化：


```
更新User Store

↓

同步缓存

↓

刷新页面

```


---

# 15. 页面生命周期处理


进入页面：

读取Store。


离开页面：

清理临时状态。


---

# 16. 大数据状态管理


禁止：


Store保存：


```
几万条列表数据

大量图片

复杂对象

```


---

正确：


```
分页加载

局部缓存

按需读取

```


---

# 17. Store模块隔离


大型项目：


模块独立。


例如：


```
modules/order


↓

stores/order.ts

```


---

# 18. 状态初始化


APP启动：


```
main.ts

↓

initStore()

↓

恢复状态

```


---

# 19. 状态异常恢复


例如：

Token失效：


```
清理用户状态

↓

重新登录

```


---

# 20. Vuex迁移规则


旧：


```javascript
store.state.user

```


新：


```typescript
userStore.userInfo

```


---

旧Mutation：


```javascript
commit()

```


新：


```typescript
action()

```


---

# 21. Cursor分析Prompt


复制：


```
请分析旧APP中的全局状态管理。


检查：


1. Singleton对象。


2. 用户Session。


3. 全局变量。


4. 本地缓存。


5. 页面共享数据。


输出：

state-analysis.md


不要修改代码。


```


---

# 22. Cursor开发Prompt


```
根据state-analysis.md。


创建Vue3 + Pinia状态管理。


要求：


1. 创建Store目录。


2. 迁移用户状态。


3. 迁移权限状态。


4. 实现持久化。


5. 添加类型定义。


6. 编写使用说明。


完成后更新progress.md。


```


---

# 23. 验收标准


满足：


```
状态统一管理

数据生命周期清晰

无重复缓存

类型完整

支持多端

```


---

# 当前阶段完成


完成：

✅ Vue3 + Pinia状态管理设计


下一阶段：

```
32-cache-strategy.md

```


下一阶段内容：

**大型 APP 缓存体系设计。**

包括：

- Storage规划
- 内存缓存
- 页面缓存
- 接口缓存
- 缓存清理
- 离线缓存策略

```