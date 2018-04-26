# SharePlugin 
## 参数信息（eventType=“pageShare”）

参数 | 参数描述 | 参数类型 | 备注
---|---|---|---
url | 分享地址 | String | 比如："www.iqiyi.com"

# 实例
## 初始化
```js
var share={
    url:"www.iqiyi.com",
}
```
## 发送事件

```js
__base__.triggerEvent("pageShare", share);
```