### 概述
UIBody是物理引擎中的刚体，它是方块刚体，圆形刚体和多边形刚体的父类，它本身是一个抽象类，不能直接创建对象。在运行时可以可见也可以不隐藏。你可以设置它的物理引擎参数，如摩擦力，弹力和密度等。密度为0表示是静态刚体，大于0表示是动态刚体。静态刚体不会有速度等动态行为，通常用来表示大地等不动的物体，但可以通过程序来移动它的位置。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***

### 事件

* **[onBeginContact](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onbegincontat_zh)** 
* **[onEndContact](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onendcontact_zh)** 
* **[onMoved](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onmoved_zh)** 

***

### 函数

* **setV(x, y)** 设置刚体的线性速度，x，y的取值为null/undefined时，保留原来的值。
 + **x** 水平方向上的速度，向右为正，向左为负。
 + **y** 垂直方向上的速度，向下为正，向上为负。

* **setVOf(name, x, y)** 设置子刚体的线性速度，x，y的取值为null/undefined时，保留原来的值。
 + **name** 子控件的名称。
 + **x** 水平方向上的速度，向右为正，向左为负。
 + **y** 垂直方向上的速度，向下为正，向上为负。

* **addV(dx, dy)** 增加刚体的线性速度。
 + **dx** 水平方向上的速度增量。
 + **dy** 垂直方向上的速度增量。

* **getV()** 获取刚体的线性速度。

* **getMass()** 获取刚体件的质量。

* **getDensity()** 获取刚体的密度。

* **setDensity(density)** 设置刚体的密度。
 + **density** 刚体的密度。

* **setSensor(isSensor)** 设置刚体的是否为感应器。
 + **isSensor** 是否为感应器。

* **applyTorque(torque)** 作用一个力矩到刚体上。
 + **torque** 力矩。

* **applyForce(forceX, forceY, x, y)** 作用一个力到刚体上。
 + **forceX** 水平方向的力。
 + **forceY** 垂直方向的力。
 + **x** 力的作用点。
 + **y** 力的作用点。

力和力矩缺省作用时间是一个时间片断，如果希望持续作用，可以通过setAutoClearForce来禁止自动清除作用力。
```
this.getWindow().setAutoClearForce(false);
```

* **setGroupIndex(groupIndex)** 设置刚体的分组，用于控制刚体之间的碰撞。具有相同负数分组的刚体之间不会碰撞。
 + **groupIndex** 刚体的分组。

***

### 示例
* [UIBox示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIBox)