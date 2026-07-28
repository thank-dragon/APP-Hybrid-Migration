# Vue3 + uni-app CI/CD自动化方案


# 1. 建设目标


建立完整发布流水线。


支持：


```
开发环境

↓

测试环境

↓

预发布环境

↓

生产环境

```


---

# 2. Git分支规范


采用：


```
main

develop

feature/*

bugfix/*

release/*

hotfix/*

```


---

# 3. 分支职责


## main


生产代码。


要求：


```
稳定

可发布

```


---

## develop


开发集成。


所有功能：

合并到这里测试。


---

## feature


功能开发。


例如：


```
feature/user-login

feature/order-page

```


---

## hotfix


线上紧急修复。


---

# 4. Commit规范


格式：


```
type(scope): message

```


例如：


```
feat(user): 添加用户登录

fix(order): 修复订单列表

refactor(api): 重构接口层

```


---

# 5. 自动检查流程


提交代码后：


执行：


```
安装依赖

↓

代码检查

↓

类型检查

↓

单元测试

↓

构建测试

```


---

# 6. Node环境管理


统一版本：


例如：


```
Node >=20

npm/pnpm统一版本

```


记录：


```
.nvmrc

package.json

```


---

# 7. 依赖缓存


CI中缓存：


```
node_modules

pnpm store

npm cache

```


减少构建时间。


---

# 8. 代码质量检查


执行：


```
eslint

prettier

vue-tsc

```


---

# 9. 自动测试


包含：


## 单元测试


测试：


```
工具函数

业务逻辑

组件

```


---

## 自动化测试


测试：


```
登录流程

核心业务流程

```


---

# 10. H5自动构建


流程：


```
git push

↓

CI启动

↓

npm build:h5

↓

生成dist

↓

部署服务器

```


---

# 11. Android自动打包


流程：


```
uni build

↓

生成Android工程

↓

Gradle构建

↓

签名

↓

APK

```


---

# 12. Android签名管理


禁止：


把签名文件提交Git。


正确：


```
CI变量保存

```


例如：


```
KEYSTORE

PASSWORD

ALIAS

```


---

# 13. iOS自动打包


流程：


```
uni build

↓

Xcode工程

↓

Archive

↓

签名

↓

IPA

```


---

# 14. iOS证书管理


保护：


```
Certificate

Provision Profile

```


使用：


```
CI Secret

```


---

# 15. 小程序自动构建


流程：


```
uni build:mp-weixin

↓

上传代码

↓

测试

↓

发布

```


---

# 16. 多环境管理


环境：


```
dev

test

prod

```


配置：


```
.env.development

.env.test

.env.production

```


---

# 17. 自动版本管理


版本来源：


```
package.json

```


发布自动生成：


```
版本号

更新时间

Commit记录

```


---

# 18. 发布流程


正式发布：


```
代码合并main

↓

CI构建

↓

测试通过

↓

人工确认

↓

发布

```


---

# 19. 回滚方案


必须支持：


```
上一版本恢复

```


保存：


```
历史APK

IPA

H5版本

```


---

# 20. 构建产物管理


保存：


```
APK

IPA

H5包

小程序包

日志

```


---

# 21. Cursor配置CI Prompt


复制：


```
请为当前Vue3 + uni-app项目设计CI/CD方案。


要求：


1. 支持Android构建。


2. 支持iOS构建。


3. 支持H5部署。


4. 支持小程序发布。


5. 支持环境管理。


6. 支持版本管理。


输出：

ci-cd-design.md


不要修改代码。


```


---

# 22. Cursor实现Prompt


```
根据ci-cd-design.md实现自动化流程。


要求：


1. 创建CI配置文件。


2. 配置自动检查。


3. 配置自动构建。


4. 配置环境变量。


5. 配置发布流程。


6. 编写使用说明。


完成后更新progress.md。


```


---

# 23. 验收标准


满足：


```
一次提交

↓

自动检查

↓

自动构建

↓

生成发布包

```


产物：


```
APK

IPA

H5

小程序

```


---

# 当前阶段完成


完成：

✅ CI/CD自动化方案


下一阶段：

```
26-team-development-standard.md

```


下一阶段内容：

多人团队协作开发规范。


包括：

- 分工方式
- Cursor协作方式
- Git规范
- Code Review
- 模块负责人制度

```