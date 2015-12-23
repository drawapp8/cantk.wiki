### 概述
**UIProgressBar**用来表示进度，**UISlider**在**UIProgressBar**基础上加了一个拖拽按钮，**UISlider**可以监听
onChanged和onChanging事件。

进度条有3种表现形式：
* 1.宽度大于高度时为水平进度条。

* 2.宽度小于高度时为垂直进度条。

* 3.宽度约等于高度时为环状进度条。

* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)

----------

### 方法
* **setValue(value, notify, animation)** 设置进度条的进度。value：进度值(0~100)。notify：是否触发onChanging和onChanged事件，animation:是否动画显示进度条的变化。

* **setPercent(value, notify, animation)** 同setValue。

* **getValue()** 获取进度值。

* **getPercent()** 同getValue。

----------------
### 事件
* **onChanging(value)** 进度值正在变化
* **onChanged(value)** 进度值调整完成

