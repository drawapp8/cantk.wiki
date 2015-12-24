### 描述
UIScene其实是一个窗口，只是为开发游戏增加了物理引擎和虚拟屏幕的支持。

它是[UINormalWindow](https://github.com/drawapp8/cantk/wiki/ui_normalwindow_zh)的子类。

***

### 属性

* **xOffset**  当场景的虚拟大小大于实际大小时，当前可视区域的X偏移量。

* **yOffset**  当场景的虚拟大小大于实际大小时，当前可视区域的Y偏移量。

* **virtualWidth**  当场景的虚拟宽度。

* **virtualHeight**  当场景的虚拟高度。

***

### 成员函数

* **setOffset(xOffset, yOffset)** 当场景的虚拟大小大于实际大小时，可以通常本函数来设置场景的可视区域。

* **replay()** 重置场景到初始状态。

* **pause()** 暂停游戏。暂停游戏后定时器，动画和物理引擎暂停工作。

* **resume()** 恢复游戏。

* **isPlaying()** 返回暂停状态。

* **toMeter(pixel)** 把长度的单位从像素转换到米。

* **toPixel(meter)** 把长度的单位从米转换到像素。

* **setAutoClearForce (autoClearForce)** 设置是否自动清除作用力。
  + ***autoClearForce* 为真则每个时间片断自动清除作用力，否则力会持续作用。

* **setCameraFollowParams(xMin, xMax, yMin, yMax)** 设置镜头自动跟随的参数。
  + ***xMin* [0-1] 角色的x < this.w * xMin时向左移动。
  + ***xMax* [0-1] 角色的x > this.w * xMax时向右移动。
  + ***yMin* [0-1] 角色的y < this.h * yMin时向上移动。
  + ***yMax* [0-1] 角色的y > this.h * yMax时向下移动。

* **setTipsImage(index)** 设置提示图片的编号。提示图片通常用于显示游戏玩法之类信息。 
  + ***index* 提示图片的编号，通常是1到5，0表示不显示。
