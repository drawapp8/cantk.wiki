### 概述
播放背景音乐。虽然本类提供了play(name)和stop(name)方法调用，但是不建议手动去调用它，只需让用户点击图标即可。因为如果对同一name的音乐文件，play次数调用比stop次数多就会出现声音重叠现象。
* **父类:** [UICheckBox](https://github.com/drawapp8/cantk/wiki/UICheckBox%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类:** 无

-----------
### 属性
无

-----------
### 方法
* **play(name)** 播放名为name的音频文件。所有基于[UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的类都可以调用playSoundMusic(name)方法播放音乐，这里的play是对它的封装。
* **stop(name)** 停止播放名为name的音频文件，此方法的参数name不必与play方法的参数name对应。
* **isPlaying** 判断是否正在播放背景音乐。

-----------
### 事件
* **onClick(point)** 反转音乐静音/播放。

-----------
### 示例
[UISoundMusic](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UISoundMusic)