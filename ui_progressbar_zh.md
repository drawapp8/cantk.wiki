### 概述
**UIProgressBar**用来表示进度，**UISlider**在**UIProgressBar**基础上加了一个拖拽按钮，**UISlider**可以监听
onChanged和onChanging事件。

进度条有3种表现形式：
* 1.宽度大于高度时为水平进度条。

* 2.宽度小于高度时为垂直进度条。

* 3.宽度约等于高度时为环状进度条。

* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)

----------------
### 事件
* **onChanging(value)** 进度值正在变化
* **onChanged(value)** 进度值调整完成

----------------
### 示例
* [UIProgressBar示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIProgressBar)
* [UISlider示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UISlider)