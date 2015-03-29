通常是phonegap没有启用meta viewport造成的。有下面几种方法解决：

1.使用固定宽度/固定高度/固定分辨率。

2.使用[viewport插件](https://github.com/drawapp8/ViewPort)

3.修改platforms/android/CordovaLib/src/org/apache/cordova/CordovaWebView.java
```
        settings.getUserAgentString();
        settings.setUseWideViewPort(true);
        settings.setLoadWithOverviewMode(true);
```