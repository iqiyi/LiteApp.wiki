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
liteapp-cli will make the bundle with your settings in app.json, so it's important

param | must | default | meaning
-- | -- | -- | --
name | yes | -- | the name of your project
version.base | yes | -- | base version , set in liteapp-base/base/version.json , 1.2 is now enabled
version.business | yes | -- | business version , version control of lite-app
src | yes | "./" | path of code source
res | yes | "./" | path of static resource
target | yes | "./" | dist path
pages | yes | -- | page array
page.name | yes | -- | your page name
page.path | yes | -- | your page path in src
index | no | -- | page name that u want to set index
tabbar.items | no | -- | tabbar setting

eg : 
```javascript
{
    "name" : "hello-world",
    "version" : {
        "business" : "1.0",
        "base" : "1.2"
    },
    "src" : "./src",
    "res" : "./res",
    "target" : "./dist",
    "pages": [
        {
            "name": "index",
            "path": "/entry/index" 
        }
    ],
    "index": "index",
	"tabbar": {
		"items": 
		[
			{
				"path" : "index",
				"unselectedIcon": "/images/tab-home.png",
				"selectedIcon": "/images/tab-home-selected.png",
				"title": "首页"
			}
		]
	}

}
```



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
