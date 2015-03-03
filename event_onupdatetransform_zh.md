### 描述
* **onUpdateTransform()** 此事件在UIElement绘制前触发，你可以改变控件的形状或者风格和效果。

例如, 你想根据指针是否按下改变字体颜色。
```javascript
this.style.textColor = this.pointerDown ? "Gold" : "Black";
```

一般来说，以下属性可供改变:

* rotation
* scale
* offsetX
* offsetY
* opacitiy
* style

### 示例
* [onUpdateTransform示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=onUpdateTransform)
