### 概述
UISelect是提供多个选项给用户，让用户选择其一的控件。 

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

可以通过getValue或者父控件的getValueOf来获取UISelect当前的值。如：
```
var me = this;
var win = this.getWindow();

var value = win.getValueOf("ui-select1-general");
win.setValueOf("ui-label-general", value);
```

***

## 事件

* **[onClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclick_zh)** 
* **[onChanged](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onchanged_zh)** 
* **[onInit](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_oninit_zh)** 

***

### 示例
[UISelect示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UISelect)

***

## 屏幕截图

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-selecter.png)

