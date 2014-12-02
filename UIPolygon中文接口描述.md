UIPolygon是物理引擎中的方块刚体。在运行时可以可见也可以不隐藏。它可以独立存在，也可以附着在精灵等其它控件上。如果附着在其它控件上，在运行时是不可见的，此时它的行为由它所在的控件表现出来。你可以设置它的物理引擎参数，如摩擦力，弹力和密度等。密度为0表示是静态刚体，大于0表示是动态刚体。静态刚体不会有速度等动态行为，通常用来表示大地等不动的物体，不过可以通过程序来移动它的位置。

多边时必须是凸多边形，点的顺序必须是顺时针的，目标最多支持5条边。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的子类。

## 事件

***

* **[onBeginContact](https://github.com/drawapp8/cantk/wiki/event-onbegincontact)** 
* **[onEndContact](https://github.com/drawapp8/cantk/wiki/event-onendcontact)** 
* **[onMoved](https://github.com/drawapp8/cantk/wiki/event-onmoved)** 

## Screenshots

***

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-polygon.png)