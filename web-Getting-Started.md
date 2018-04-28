## Getting Started
--- 
### 1.init project
```
mkdir my-project   #创建项目目录
cd my-project   #进入项目
npm init   #创建package.json
```

---
### 2.install liteApp dependencies
```
npm i --save liteapp-base@0.0.1 liteapp-cli@^0.0.1
```
you may get a problem with installing node-sass , refer to the issue
> https://github.com/lmk123/blog/issues/28

---
### 3.set app.json

> app.json具体参数与意义参见：
> TODO

---
### 4.get started

```
# development
lite-app --config ./app.json --env dev --target web
```
```
# production
lite-app --config ./app.json --env prod --target app
```

#### view in web (development type) ： 
https://locahost:8080/pages/${bundleName}/web.html

---

##### scripts in package.json will be better
> tips : user lite-app cli without install package globally will cause the error [command not found in path]
> refer to package.json docs in npm https://docs.npmjs.com/files/package.json#bin
```
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "lite-app --config ./app.json --env dev --target web",
    "build": "lite-app --config ./app.json --env prod --target app"
  },
```
##### lite-app cli参数定义
* config : 配置文件地址
* env 
1.dev : 调试环境，不会生成具体文件，具备watch功能
2.prod : 打包，放置于app.json中定义的target目录中
* target 
1. app : app端运行（使用native api与组件）
2. web : web端运行，对native功能做了兼容处理
