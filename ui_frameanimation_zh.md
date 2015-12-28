UIFrameAnimation它是多张图片轮流显示，以形成动画效果。图片可以分组，比如角色跑，跳，攻击，每个动画是一组图片，播放时指定组名就行了。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的子类。

--------
###属性

* **playing** 是否正在播放

--------
### 方法

* **gotoAndPlay(startFrame, endFrame, repeatTimes, onDone, onOneCycle)** 播放指定范围的图片。
    * *repeatTimes* 是播放的次数。
    * *onDone* 是播放完成的回调函数。
    * *onOneCycle* 是播放一次的回调函数。

* **play(groupName, repeatTimes, onDone, onOneCycle)** 播放指定组名的图片。
    * *repeatTimes* 是播放的次数。
    * *onDone* 是播放完成的回调函数。
    * *onOneCycle* 是播放一次的回调函数。

* **setFrameRate(frameRate)** 设置播放的帧率。

## 事件

***

* **[onClick](https://github.com/drawapp8/cantk/wiki/event-onclick)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event-onupdatetransform)** 
* **[onBeginContact](https://github.com/drawapp8/cantk/wiki/event-onbegincontact)** 
* **[onEndContact](https://github.com/drawapp8/cantk/wiki/event-onendcontact)** 
* **[onPointerDown](https://github.com/drawapp8/cantk/wiki/event-onpointerdown)** 
* **[onPointerMove](https://github.com/drawapp8/cantk/wiki/event-onpointermove)** 
* **[onPointerUp](https://github.com/drawapp8/cantk/wiki/event-onpointerup)** 
* **[onDoubleClick](https://github.com/drawapp8/cantk/wiki/event-ondoubleclick)** 
* **[onMoved](https://github.com/drawapp8/cantk/wiki/event-onmoved)** 

-----------

###示例

```javascript
var me = this;
var win = this.getWindow();

//播放分组动画
win.find("ui-frame-animation2-general").play("fire_1",  4, function() {
    console.log("play animation done");
}, function() {
    console.log("play one time done");
});

//播放指定帧
win.find("ui-frame-animation-general").gotoAndPlay(0, 5, 4, function() {
    console.log("play animation done");
}, function() {
    console.log("play one time done");
});
```