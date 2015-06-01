UIImage用来显示一张图片。UIImage可以设置多张图片，但只有一张是当前显示的图片，其它图片是备用图片(目前为15张，可以增加)。可以用setValue设置备用图片为当前显示的图片。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### Events

* **[onClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onupdatetransform_zh)** 

***

### 方法
* **setValue(value)** 设置图片。
 + **value** 可以是图片的URL，也可以是备用图片的索引(0-14)。

* **getValue()** 获取当前显示图片的URL。

* **setImageSrc(src)** 设置图片的URL。

* **getImageSrc(type)** 获取图片的URL。
 + **type** 图片的用途（可选）。可以是UIElement.IMAGE_DEFAULT,option_image_0,...,option_image_14。UIElement.IMAGE_DEFAULT是当前显示的图片，其它是备用图片。

* **getHtmlImage(type)** 获取图片的HTMLImage对象。
 + **type** 图片的用途（可选）。可以是UIElement.IMAGE_DEFAULT,option_image_0,...,option_image_14。UIElement.IMAGE_DEFAULT是当前显示的图片，其它是备用图片。

示例：

```
//显示指定URL的图片。
this.setValue(“http://www.tangide.com/images/demos/3.jpg”);

//使用第一张备用图片。
this.setValue(0);

//查看当前图片的URL。
console.log(this.getValue());

```

### 示例
[UIImage示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIImage)