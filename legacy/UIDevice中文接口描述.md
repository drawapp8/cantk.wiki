UIDevice 就是一个在PC浏览器中的手机等设备的模拟器。在集成开发环境中，它包含切换窗口的按钮，切换横屏和竖屏的按钮，预览和编辑的按钮，和一个显示屏幕。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)的子类。

***

## 属性
***

* *config* 设置的配置信息。
  * *screenX* 屏幕的X坐标。
  * *screenY* 屏幕的Y坐标。
  * *screenW* 屏幕的宽度。
  * *screenH* 屏幕的高度。
  * *platform* 平台名称，如 "android", "iphone", "winphone", "firefox", "tizen".
  * *lcdDensity* LCD的密度，如 "xxhdpi", "xhdpi", "hdpi", "mdpi", "ldpi"。

## 成员函数

***
* *setDirection(direction)* 设置设备的方向，一般不需要。
  * *direction* 可选值有UIDevice.LANDSCAPE和UIDevice.PORTRAIT。

* *snapIt()* 对当前窗口截屏。

## 截屏效果图

***

运行模式:

![Running Mode](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/uidevice-running-mode.png)


设计模式:

![Design Mode](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/uidevice-design-mode.png)