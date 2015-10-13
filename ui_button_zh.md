### 概述

UIButton在被点击后触发一个回调函数，可以表现为图片或文字。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***

### 图片
* UIElement.IMAGE_NORMAL 正常时的图片。
* UIElement.IMAGE_ACTIVE 按下时的图片。
* UIElement.IMAGE_FOCUSED 得到焦点时的图片。
* UIElement.IMAGE_DISABLE 禁用时的图片。
* "option_image_0" 备用图片0
* "option_image_1" 备用图片1
* "option_image_2" 备用图片2
* "option_image_3" 备用图片3
...
* "option_image_14" 备用图片14

示例：切换正常时的图片
```
this.setImage(UIElement.IMAGE_NORMAL, this.getImageByType("option_image_0"));
this.setImage(UIElement.IMAGE_FOCUSED, this.getImageByType("option_image_0"));
```
或
```
this.setImage(UIElement.IMAGE_NORMAL, 0);
this.setImage(UIElement.IMAGE_FOCUSED, 0);
```

### 事件

* **[onClick](https://github.com/drawapp8/cantk/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event_onupdatetransform_zh)** 

***

### 屏幕截图

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-button.png)
