### 概述
**UISoundEffects** 用于播放或者停止游戏或者应用中的音效，只会播放一次，这个类是音效的开关，具体播放音效的接口，参见[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)。

* **父类**：[UICheckBox](https://github.com/drawapp8/cantk/wiki/ui_checkbox_zh)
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
