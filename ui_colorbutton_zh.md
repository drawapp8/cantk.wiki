### 概述
UIColorButton 颜色按钮，类似于颜色块，可以表现为矩形，圆角矩形或圆形，但是它按下时颜色或有所变通。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

--------

###属性
* **roundRadius** 圆角半径
* **roundStyle** 圆角类型
* **style** 类型
 + **fillColor** 填充颜色
 + **lineColor** 线条颜色
 + **lineWidth** 线宽

###方法
* **getRoundStyle()** 获取圆角类型。RoundRect.TL：左上圆角，RoundRect.TR：右上圆角，RoundRect.BL：左下圆角，RoundRect.BR：右下圆角，返回值是圆角的或值。

***

### 事件

* **[onClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onupdatetransform_zh)** 

-------
###示例
```javascript
var me = this;
var win = this.getWindow();

var colorTile = win.find("ui-color-tile-general").setVisible(true);
colorTile.style.fillColor = "rgba(255, 0, 0, 255)";
colorTile.style.lineWidth = 5;
```