UIScene其实是一个窗口，只是为开发游戏增加了物理引擎和虚拟屏幕的支持。

它是[UINormalWindow](https://github.com/drawapp8/cantk/wiki/UINormalWindow%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的子类。

## 属性
***

* **xOffset**  当场景的虚拟大小大于实际大小时，当前可以区域的X偏移量。

* **yOffset**  当场景的虚拟大小大于实际大小时，当前可以区域的Y偏移量。

## 成员函数

***

* **setOffset(xOffset, yOffset)** 当场景的虚拟大小大于实际大小时，可以通常本函数来设置场景的可视区域。

* **replay()** 重置场景到初始状态。

* **toMeter(pixel)** 把长度的单位从像素转换到米。

* **toPixel(meter)** 把长度的单位从米转换到像素。

## 事件

***
