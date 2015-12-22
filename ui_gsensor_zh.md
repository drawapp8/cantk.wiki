### 描述
UIGsensor 用来设置或获取设备重力感应变化。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### 成员函数

* **setEnable (enable)** 如果enable为true，则监听onDeviceOrientation事件，否则不监听，即onDeviceOrientation不触发。

### 事件

* **onDeviceOrientation(x, y, z, event)** 可以在这个事件中获取当前重力感应的三个方向的值。