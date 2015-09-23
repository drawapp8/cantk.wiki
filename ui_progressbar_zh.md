### 概述
**UIProgressBar**用来表示进度，**UISlider**在**UIProgressBar**基础上加了一个拖拽按钮，**UISlider**可以监听
onChanged和onChanging事件。

进度条有3种表现形式：
* 1.宽度大于高度时为水平进度条。

* 2.宽度小于高度时为垂直进度条。

* 3.宽度约等于高度时为环状进度条。

* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类：** 无

---------------
### 属性
* **value** 进度值

---------------
### 方法
* **setValue(value, notNotify)**  设置当前进度值，如果是UISlider并且notNotify为true的话，会触发onChanged和onChanging事件
* **getValue()** 获取当前进度值

----------------
### 事件
* **onChanging(value)** 进度值正在变化
* **onChanged(value)** 进度值调整完成

----------------
### 示例
* [UIProgressBar示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIProgressBar)
* [UISlider示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UISlider)