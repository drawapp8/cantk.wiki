### 概述

UIHTML主要用于嵌入视频。运行时可以通过setValue设置视频的URL。

**注意：**设置URL或其它属性后需要调用reload才能生效。

它是[UIHtml](https://github.com/drawapp8/cantk/wiki/ui_html_zh)的子类。

示例：
```
var me = this;
var win = this.getWindow();

var video = win.find("ui-video-general")
video.setValue("http://www.w3school.com.cn/i/movie.ogg");
video.reload();
```