# LoadingPlugin
## 参数信息（eventType=“loading”）
参数 | 参数描述 | 参数类型 | 备注
---|---|---|---
action | 行为 | String | "show"表示显示,"hide"表示不显示
cancelable | 点击空白处是否会被取消 | boolean | 

# 实例
## 初始化
```js
var load={
action:"show",
cancelable:true,
};
```
## 发送menu事件

```js
__base__.triggerEvent("loading", load);
```
