### 概述
UIBitmapFontText用图片来表示文字信息的控件。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。


***

### 图片
* UIElement.IMAGE_NORMAL 正常时的背景图片。
* UIElement.IMAGE_NORMAL_FG 正常时的图片。

* "option_image_0" 备用图片0
* "option_image_1" 备用图片1
* "option_image_2" 备用图片2
* "option_image_3" 备用图片3

注：备用图片在IDE的图片属性页的图片用途里显示为"图片_X"

参考[如何在程序中修改控件的图片](https://github.com/drawapp8/cantk/wiki/%E5%A6%82%E4%BD%95%E5%9C%A8%E7%A8%8B%E5%BA%8F%E4%B8%AD%E4%BF%AE%E6%94%B9%E6%8E%A7%E4%BB%B6%E7%9A%84%E5%9B%BE%E7%89%87)

示例(把备用图片0设置为NORMAL状态的图片)：
```
this.setImage(UIElement.IMAGE_NORMAL, 0);
```


### 事件

* **[onClick](https://github.com/drawapp8/cantk/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event_onupdatetransform_zh)** 

***