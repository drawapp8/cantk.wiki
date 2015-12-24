### 概述
UIBitmapFontText用图片来表示文字信息的控件。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

------------

### 方法
* **setImageWithRowCols(image, rows, columns)** 设置控件的图片以及图片的行列数。
 + **image** 图片。参考[如何在程序中修改控件的图片](https://github.com/drawapp8/cantk/wiki/%E5%A6%82%E4%BD%95%E5%9C%A8%E7%A8%8B%E5%BA%8F%E4%B8%AD%E4%BF%AE%E6%94%B9%E6%8E%A7%E4%BB%B6%E7%9A%84%E5%9B%BE%E7%89%87)
 + **rows** 图片的行数。
 + **columns** 图片的列数。

示例(把备用图片0设置为当前的图片)：
```javascript
this.setImageWithRowCols(0, 5, 3);

```
```javascript
this.setImage(UIElement.IMAGE_NORMAL_FG, 0);
```

### 事件

* **[onClick](https://github.com/drawapp8/cantk/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event_onupdatetransform_zh)** 

***