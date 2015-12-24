### 概述
定时器。用于实现定时操作，可以通过setEnable启用或关闭定时器。定时器用来代替javascript原生的setInterval和setTimeout方法，它会在窗口退到后台自动暂停，取消预览时自动停止。

* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)
* **已知直接子类：** 无

----------------
### 属性
* **times** 触发的次数，默认为100000000。
* **duration** 触发周期，默认为500，单位为ms。
* **delayStart** 延迟首次定时器启动的时间，默认是0，单位是ms。

----------------
### 方法
* **getElapsedTime()** 获取当前时刻到下次定时器触发时刻的时间差。
* **start()** 启动定时器，如果你的默认没有启动定时器，需要在运行时开启，则可以调用这个方法来启动。
* **stop()** 停止定时器
* **pause()** 暂停定时器
* **resume()** 恢复定时器

----------------
### 事件：
* **onTimeout()** 定时器超时回调方法

