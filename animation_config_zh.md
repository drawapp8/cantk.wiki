函数animate的参数config可以是预定义动画的名字，也可以是下面的结构：
 + **config.delay** 延迟播放时间，单位为毫秒。
 + **config.duration** 动画持续时间，单位为毫秒。
 + **config.xStart** 控件的X坐标起始位置。
 + **config.yStart** 控件的Y坐标起始位置。
 + **config.x** 控件的X坐标结束位置。
 + **config.xEnd** 控件的X坐标结束位置。
 + **config.y** 控件的Y坐标结束位置。
 + **config.yEnd** 控件的Y坐标结束位置。
 + **config.opacityStart** 控件的透明度起始值(取值0-1)。
 + **config.opacity** 控件的透明度结束值(取值0-1)。
 + **config.opacityEnd** 控件的透明度结束值(取值0-1)。
 + **config.rotationStart** 控件的角度起始值(单位为幅度)。
 + **config.rotation** 控件的角度结束值(单位为幅度)。
 + **config.rotationEnd** 控件的角度结束值(单位为幅度)。
 + **config.scaleXStart** 控件的X轴缩放比起始值。
 + **config.scaleX** 控件的X轴缩放比结束值。
 + **config.scaleXEnd** 控件的X轴缩放比结束值。
 + **config.scaleYStart** 控件的Y轴缩放比起始值。
 + **config.scaleY** 控件的Y轴缩放比结束值。
 + **config.scaleYEnd** 控件的Y轴缩放比结束值。
 + **config.scaleStart** 控件的缩放比起始值。
 + **config.scale** 控件的缩放比结束值。
 + **config.scaleEnd** 控件的缩放比结束值。
 + **config.interpolator** 控件动画插值器，目前支持三种：'linear'(匀速)、'bounce'(反弹)、'accelerate'（加速）、'accelerate-decelerate'（先加速后减速），可以分别简写为：'l'、'b'、'a'、'ad'。
 + **config.onDone(name)** 动画完成时的回调函数，如果参数onDone不为空，优先使用参数的onDone。
 + **config.actionWhenBusy** 动画正在进行时，处理本次请求的方法：“replace”:表示替换当前动画，"append":追加到当前动画后面播放。

示例：

让控件从x=100，移动到x=300：
```
this.animate({xStart:100, xEnd:300});
```
让控件从当前位置移动到x=300：
```
this.animate({x:300});
```

让控件在x=100和300之间往返运动：
```
var toLeft ={xStart:100, xEnd:300};
var toRight = {xEnd:100, xStart:300}
toLeft.next = toRight;
toRight.next = toLeft;
this.animate(toLeft);
```

如果需要从一个状态变化到另外一个状态，请用Start/End方式，如果从当前的状态变化到另外一个状态，直接指定它的值就行了。

----------
###示例
[如何使用animate](https://github.com/drawapp8/cantk/wiki/animation_demo_zh)