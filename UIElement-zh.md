UIElement是所有组件的基类，它通常是一个矩形区域，有一定的外观形状，并能处理用户事件。

***

## 属性
***

* **x**  在父控件中的X坐标。

* **y**  在父控件中的Y坐标。

* **w**  控件的宽度。

* **h**  控件的高度。

* **type**  控件的类型（请不要修改它）。

* **name**  控件的名称。

* **visible**  控件是否对用户可见。

* **enable**   控件是否接受用户事件（对于刚体来说，同时会设置刚体的Active属性）。

* **style**    控件的外观属性，如果字体和填充颜色等。参考[Style](https://github.com/drawapp8/cantk/wiki/style)

* **scale**  控件的缩放系数。

* **rotation**  控件的旋转角度（幅度）。

* **opacity**  控件的透明度。

* **children** 控件的子控件（数组）。 

* **parentShape**  控件的父控件。

## 成员函数

***

* **setText(text)**  设置控件的文本内容，如控件上的文字。

* **getText()**  获取控件的文本内容，如控件上的文字。

* **setV(x, y)**  设置控件的线性速度（仅对刚体有效），x，y的取值为null/undefined时，保留原来的值。

* **setPosition(x, y)**  设置控件的位置。

* **setValue(value)**  设置控件的值，不同控件的值有不同的意义，如进度条的值时进度，按钮的值就是上面的文本。

* **getValue()**  获取控件的值。

* **setName(name)**  设置控件的名称（通常在属性对话框时设置就行了，运行时一般不需要修改）。

* **getName()**  获取控件的名称。

* **find(name, recursive)**  通常过名称去查找子控件，recursive为true表示递归查找。

* **animate(config)**  让控件动起来。
    * *config.duration* 动画持续时间，单位为毫秒。
    * *config.xStart* 控件的X坐标起始位置。
    * *config.yStart* 控件的Y坐标起始位置。
    * *config.wStart* 控件的宽度起始位置。
    * *config.hStart* 控件的高度起始位置。
    * *config.xEnd*   控件的X坐标结束位置。
    * *config.yEnd*   控件的Y坐标结束位置。
    * *config.wEnd*   控件的宽度结束位置。
    * *config.hEnd*   控件的高度结束位置。
    * *config.opacityStart* 控件的透明度起始值。
    * *config.opacityEnd* 控件的透明度结束值。
    * *config.rotationStart* 控件的角度起始值。
    * *config.rotationEnd* 控件的角度结束值。
    * *config.scaleStart* 控件的缩放比起始值。
    * *config.scaleEnd* 控件的缩放比结束值。
    * *config.onDone* 动画完成时的回调函数。

* **postRedraw(rect)**  请求系统重画控件。
  * *rect*  要求更新区域，一般为null。

* **addChild(child)**  Add an element into this element as a child.
  * *child*  The element to add.

* **dupChild(name)**  duplicate a child.
  * *name*  the name of the child.

* **removeChild(child)**  Remove an element from the children array.
  * *child*  The element to remove.

* **openWindow(name, onWindowClose, closeCurrent, initData)**  Open a new window.
  * *name*  The name of new window.
  * *onWindowClose*  Callback function, it will be called when new window closed.
  * *closeCurrent*  If close current window before open new window.
  * *initData*  The init data for new window, you can get it in the event onOpen/onBeforeOpen Event of window.

Example:

To open the window named "win-bonus" in the onClick event handler of a button.
```
this.openWindow("win-bonus", 
	function (retInfo) {console.log("window closed.");});
```

* **closeWindow(retInfo)**  Close current window.
  * *retInfo*  The parameter will be passed to callback function of onWindowClose specified when openWindow.

Example:

To close current window in the onClick event handler of a button.
```
var retCode = 0;
this.closeWindow(retCode);
```

## Events
***

* **[onClick](https://github.com/drawapp8/cantk/wiki/event-onclick)** 
