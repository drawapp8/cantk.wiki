# 1. 使用TangIDE的排行榜组件

**引入SDK**

+ 1.`TangIDE`支持的游戏SDK地址:*http://www.i5r.com.cn/sdk/scripts/sdk.js*。
+ 2. 在`选项`>`项目设置`>`外部jsURL`填入该地址

---
**放置排行榜组件**

+ 1. 在TangIDE左侧面板找到排行榜组件拖入场景区域
+ 2. 默认使用`总排行榜`即可

---
**保存分数**
``` javascript
GameSDK.getInstance().saveScore((Math.random*(100 - 1) + 1), function(ret) {
    console.debug('saveScore return:', JSON.stringify(ret)); 
});
```
---
**live demo**
*http://www.i5r.com.cn/apprun-wechatoSjbMs7GPu-gH9dZ4tsoo52y4gmo%7C21442379386433.html*
