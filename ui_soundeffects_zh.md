### 概述
**UISoundEffects** 用于播放或者停止游戏或者应用中的音效，只会播放一次，这个类。

* **父类**：[UICheckBox](https://github.com/drawapp8/cantk/wiki/UICheckBox%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类**：无

---------------
### 属性
* **value** 取值为true/false，表示当前是否为静音状态。

---------------
### 方法
* **setValue(value)** 设置播放/停止音效。
* **getValue()** 获取是否使能音效播放。 
* **isPlaying()** 同getValue()。

---------------
### 事件
* **onChanged()** 音效播放/停止状态被改变。
