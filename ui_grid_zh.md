UIGrid是一个网格型的容器，里面的子控件按行列排列。 

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### 成员函数

* **setRows(value)**  设置行数。
  * *value*   行数，它的取值大于20，就会被当作行的高度。

* **setCols(value)**  设置列数。
  * *value*   列数，它的取值大于20，就会被当作列的宽度。

* **getRows()**  获取行数。

* **getCols()**  获取列数。

* **getChildByRowCol(row, col)**  获取指定行列位置的子元素。
  * *row*   行序数(从0开始)。
  * *col*   列序数(从0开始)。

* **getChildRow(child)**  获取子元素的行序数(从0开始)。
  * *child*  子元素。

* **getChildCol(child)**  获取子元素的列序数(从0开始)。
  * *child*  子元素。

* **getIndexOfChild(child)**  获取子元素的位置序数(从0开始)。
  * *child*  子元素。

* **getChild(index)**  通过位置序数(从0开始)获取子元素。
  * *index*  子元素的位置序数。

* **exchangeTwoChildren(child1Index, child2Index, enableAnimation)**  交换两个子元素。
  * *child1Index*  子元素1的位置序数。
  * *child2Index*  子元素2的位置序数。
  * *enableAnimation*  是否开启动画效果。

* **setCheckable(checkable)**  设置是否允许勾选子项。
  * *checkable*  true允许勾选子项,false不允许勾选子项。

注意：请在Grid的图片用途里设置**勾选时的指示图标** 否者不会出现勾选效果！！！

* **setChildChecked (index, checked)**  设置子项的勾选状态。
  * *index*  子项的位置序数。
  * *checked*  true勾选子项,false不勾选子项。

* **isChildChecked(index)**  获取子项的勾选状态。
  * *index*  子项的位置序数。

```
this.setCheckable(true);
this.setChildChecked(1, true);
this.setChildChecked(3, true);
```
* **triggerDeleteMode()**  进入/退出删除模式。删除模式有点类似iOS上，长按应用图标，图标进入单摆运动，同时显示一个X，此时点击图标，删除对应的子项。

注：


***

### 事件


* **[onClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclick_zh)** 

* **[onInit](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_oninit_zh)** 

***

## 屏幕截图

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-grid.png)

![2](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-grid-1.png)