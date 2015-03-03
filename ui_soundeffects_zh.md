### 概述
**UISoundEffects**用于播放游戏或者应用中的音效，只会播放一次。

* **父类**：[UICheckBox](https://github.com/drawapp8/cantk/wiki/UICheckBox%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类**：无

---------------
### 属性
* **value** 取值为true/false，表示当前是否为静音状态。

---------------
### 方法
* **play(name)** 播放name的音频文件。名字只要指定文件名，无需全路径。所有继承子UIElement的类都可以通过调用[UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的playSoundEffect(name)也可以实现播放音效，这里的play是对该方法的封装。

---------------
### 事件
* **onClick(point)** 反转音效静音/播放，如果静音，所有的音效都不会播放。

---------------
### 示例
[UISoundEffects示例](http://osgames.duapp.com/gamebuilder.php?appid=osgames1-191423021537646)