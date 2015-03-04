### 概述
**UIStatus**用来表示的状态进度，通常作为子控件用来表示父控件的状态，比如怪物的血量，主角生命值。UIStatus与[UIProgressBar](https://github.com/os-games-html5/gamebuilder-doc/wiki/UIProgressBar%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)类似，但是前者用多与游戏，后者多用于应用。
* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类：** 无

--------------
### 属性
* **value** 状态值

--------------
### 方法
* **setValue(value)** 设置状态值，参数0~100
* **getValue()** 获取当前状态值

--------------
### 事件
* **onBecomeZero()** 状态值变为0时触发
* **onBecomeFull()** 状态值变为100时触发
* **onChanged(value)**  状态值被改变时触发

--------------
### 示例
[UIStatus示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIStatus)