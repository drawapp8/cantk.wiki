### 描述
* **onOpen(initData)** 这是UIWindow的方法，此事件在window/dialog打开后触发。
  * *initData*  从openWindow函数传过来的初始化数据。

-----------
###示例
* 打开窗口:
```javascript
 this.openWindow("win-test", 
	function (retCode) {console.log("window closed.");}, false, "It is the title");
```
* 处理onOpen事件:
```
 //这里initData就是openWindow的最后一个参数"It is the title"。
 console.log(initData);
```
* [onOpen事件示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=onOpen)