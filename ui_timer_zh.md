### 概述
定时器。用于实现定时操作，可以通过setEnable启用或关闭定时器。

* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类：** 无

----------------
### 属性
* **times** 触发的次数，默认为100000000。
* **duration** 触发周期，默认为500，单位为ms。
* **delayStart** 延迟首次定时器启动的时间，默认是0，单位是ms。

----------------
### 方法
* **getElapsedTime()** 获取当前时刻到下次定时器触发时刻的时间差。
* **start()** 启动定时器
* **stop()** 停止定时器
* **pause()** 暂停定时器
* **resume()** 恢复定时器

----------------
### 事件：
* **onTimeout()** 定时器超时回调方法