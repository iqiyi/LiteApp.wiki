# StoragePlugin
## 参数信息（eventType=“storage”）
参数 | 参数描述 | 参数类型 | 备注
---|---|---|---
packageId | 小程序包名 | String | 用以命名".db"文件
key | 键 | String | 默认为false
data | 数据 | String | action="delete"时无效
sync | 是否同步 | boolean |默认为false。 true为同步，false为异步。
action | 操作类型 | String | “insert”为插入，“delete”为删除。
success | 执行成功后的回调 | function | 
fail | 执行失败后的回调 | function | 

## 注意
在insert状态下如果已存在该key的值，那么会覆盖原来的值。

# 实例
## 初始化data

```js
var mStorage={
packageId:"miniIqiyi",
key:"hehe",
data:"aaaaaaaaaaaaaaaaaaaaaa",
sync:false,
action:"insert",
success:function(){
    console.log("storagePlugin success");
},
fail:function(){
    console.log("storagePlugin fail");
},
}
```
## 发送事件

```js
__base__.triggerEvent("storage", mStorage);
```
