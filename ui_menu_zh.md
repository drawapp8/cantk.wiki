### 概述

UIMenu是菜单。菜单缺省时是隐藏的，只在特定情况才显示出来。菜单是一个容器，里面可以放按钮，列表项，文字和图片等控件。

菜单在显示或隐藏时，可以开启或关闭动画，动画可以是缺省的，也可以是自定义的。

对于自定义动画：显示动画名称必须是"show",隐藏动画名称必须是"hide"。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。


### 方法
* **show()** 显示菜单
* **hide()** 隐藏菜单
* **setVisible(visible)** visible为true，相当于调用show(), visible为false，相当于调用hide()。

***
### 事件

* **[onClick](https://github.com/drawapp8/cantk/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event_onupdatetransform_zh)** 

注意：一般不需要处理菜单的事件，处理菜单项的事件就行了。

***
### 示例
```javascript
var me = this;
var win = this.getWindow();
//显示菜单
win.find("ui-menu-1").show();
```

