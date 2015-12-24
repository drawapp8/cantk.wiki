### 概述

UIHTML主要用于在特殊情况下嵌入HTML代码。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

----------

### 方法

* **setHtmlContent(htmlContent)** 设置控件的HTML内容。

* **getHtmlContent()** 获取控件的HTML内容。

* **reload()** 重新生成HTML对象(修改属性后需要调用一下才能生效)。

----------------

###示例
```javascript
var content = "<html> \
 \
<body> \
 \
<h1>This is heading 1<\/h1> \
<h2>This is heading 2<\/h2> \
<h3>This is heading 3<\/h3> \
 \
<p>标题文本<\/p> \
 \
</body> \
</html>";

var me = this;
var win = this.getWindow();

var htmlView = win.find("ui-html-general")；
htmlView.setHtmlContent(content);
htmlView.reload();
```

----------

###参考文档
[如何产生一个微信可扫描的图片](https://github.com/drawapp8/cantk/wiki/%E5%A6%82%E4%BD%95%E4%BA%A7%E7%94%9F%E4%B8%80%E4%B8%AA%E5%BE%AE%E4%BF%A1%E5%8F%AF%E6%89%AB%E6%8F%8F%E7%9A%84%E5%9B%BE%E7%89%87)
