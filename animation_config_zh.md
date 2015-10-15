函数animate的参数config可以是预定义动画的名字，也可以是下面的结构：

 + **config.duration** 动画持续时间，单位为毫秒。
 + **config.xStart** 控件的X坐标起始位置。
 + **config.yStart** 控件的Y坐标起始位置。
 + **config.wStart** 控件的宽度起始位置。
 + **config.hStart** 控件的高度起始位置。
 + **config.xEnd** 控件的X坐标结束位置。
 + **config.yEnd** 控件的Y坐标结束位置。
 + **config.wEnd** 控件的宽度结束位置。
 + **config.hEnd** 控件的高度结束位置。
 + **config.opacityStart** 控件的透明度起始值。
 + **config.opacityEnd** 控件的透明度结束值。
 + **config.rotationStart** 控件的角度起始值。
 + **config.rotationEnd** 控件的角度结束值。
 + **config.scaleXStart** 控件的X轴缩放比起始值。
 + **config.scaleXEnd** 控件的X轴缩放比结束值。
 + **config.scaleYStart** 控件的Y轴缩放比起始值。
 + **config.scaleYEnd** 控件的Y轴缩放比结束值。
 + **config.interpolator** 控件动画插值器，目前支持三种：'linear'(匀速)、'bounce'(反弹)、'accelerate'（加速）、'accelerate-decelerate'（先加速后减速），可以分别简写为：'l'、'b'、'a'、'ad'。
 + **config.onDone(name)** 动画完成时的回调函数，如果参数onDone不为空，优先使用参数的onDone。
 + **config.actionWhenBusy** 动画正在进行时，处理本次请求的方法：“replace”:表示替换当前动画，"append":追加到当前动画后面播放。
