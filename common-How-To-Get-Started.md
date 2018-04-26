# How To Getting Started

## Web Getting Started

------

### 1.初始化一个项目

```
mkdir my-project   #创建项目目录
cd my-project   #进入项目
npm init   #创建package.json
```

------

### 2.安装liteApp依赖

```
npm i --save @iqiyi/liteapp-base@0.0.1 @iqiyi/liteapp-cli@^0.0.1
```

在安装时可能会遇到node-sass安装失败问题，解决方法参考

> https://github.com/lmk123/blog/issues/28

------

### 3.配置app.json

> app.json具体参数与意义参见：
> TODO

------

### 4.开始开发

```
# 调试
lite-app --config ./app.json --env dev --target web
```

```
# 生产
lite-app --config ./app.json --env prod --target app
```

#### 查看页面 ：

https://locahost:8080/pages/${bundleName}/web.html

------

##### 推荐将命令写入package.json - scripts以钩子形式调用

> tips : 直接运行cli命令会报错 [command not found in path]
> 参考package.json的cli功能 https://docs.npmjs.com/files/package.json#bin

```
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "lite-app --config ./app.json --env dev --target web",
    "build": "lite-app --config ./app.json --env prod --target app"
  },
```

##### lite-app cli参数定义

- config : 配置文件地址
- env 
  1.dev : 调试环境，不会生成具体文件，具备watch功能
  2.prod : 打包，放置于app.json中定义的target目录中
- target 

1. app : app端运行（使用native api与组件）
2. web : web端运行，对native功能做了兼容处理

## iOS  Getting Started

```objective-c
#import "QIYIMPViewNavController.h"
...
    _asset =[[QIYIAssetsImpl alloc] init];
    _delegateImpl = [[QIYIDelegateImpl alloc] init];
    QIYIMPViewNavController* vc = [QIYIMPViewNavController alloc];
    vc = [vc init:_asset delegate:_delegateImpl];
    [self presentViewController:vc animated:YES completion:^{
    }];
```

## Android  Getting Started

小程序有两种启动模式，分别为小程序包启动模式和小程序页面启动模式，每种模式均支持离线化和预热加载，在尚未进行预热的情况下，也仍然可以正确加载并展示小程序页面。

####  小程序包模式

小程序包模式会加载一个具有特定 ID 的程序包，小程序包是一个zip文件，并且需要包含一conf/Manifest.js 声明文件，用于声明小程序包含的各个页面以及对应的小程序框架版本。
需要用小程序包模式启动时，可以调用如下方法： 

```java
/**
* 使用这个方法启动一个小程序包
* @param miniProgramID 需要启动的小程序包的ID
* @param needUpdate 小程序包是否需要进行更新
* @param context 传入Android上下文
**/
public static void startMiniProgram(String miniProgramID, boolean needUpdate, Activity context)
```

#### 小程序页面模式

小程序页面模式需要开发者自行获取小程序页面代码，并且启动一个独立的小程序页面,与小程序包模式类似

```java
/**
* 使用这个方法启动一个小程序单页面
* @param pageJS 小程序页面javascript
* @param context 传入Android上下文
*/
public static void startMiniProgramSinglePage(String pageJS,Activity context)
```

#### 小程序预热

小程序会使用webview作为显示容器，因webview需要一定时间才能完成首次加载，我们可以根据自己的情况进行小程序预热，在预热时会在webview中启动小程序框架，所以预热仅可以对最近几个框架版本的小程序生效，不再兼容的小程序启动时                                                                        会运行在兼容模式，不能使用预热完成的容器。

```java
/**
* 使用这个方法预热小程序
* @param count 预热的容器个数
* @param context 传入Android上下文
*/
public static void prepareMiniProgram(int count,Activity context)
```

#### 小程序清理

小程序会启动一个单独的进程运行，如果需要清理小程序进程，可以调用下列API

```java
/**
* 使用这个方法清理小程序
* @param context 传入Android上下文
*/
public static void killMiniProgram(Activity context)
```

### 