# ShortCutPlugin
## 参数信息（eventType=“shortCut”）

参数 | 参数描述 | 参数类型 | 备注
---|---|---|---
miniProgramId | 小程序id | String | 
needUpdate | 是否需要网络获取更新 | boolean | 
iconPath | 桌面小程序图标 | String | 
name | 桌面小程序名称 | String | 

# 实例
## 初始化
```js
var mShortCut={
    miniProgramId:"new_mp_package",
    needUpdate:true,
    iconPath:"res/images/name_icon@3x.png",
    name:"爱奇艺桌面小程序"
}
```
## 发送事件

```js
__base__.triggerEvent("shortCut", mShortCut);
```