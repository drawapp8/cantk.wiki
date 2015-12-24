### 概述
UIWindow是普通窗口和对话框的基类。普通窗口覆盖整个窗口管理器，后面的窗口不会显示，而对话框则通常只占据窗口管理器的一部分。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***

### 成员函数
* **setTimeout(code,millisec)** 指定的毫秒数后调用函数。当前窗口关闭时自动清除该定时器。
* **clearTimeout(id_of_settimeout)** 取消由 setTimeout() 设置的定时器。
* **setInterval(code,millisec)** 按照指定的周期（以毫秒计）来调用函数。当前窗口关闭时自动清除该定时器。
* **clearInterval(id_of_setinterval)** 取消由 setInterval() 设置的定时器。
* **setAnimHint(animHint)** 设置窗口入场/出场动画。
 + **animHint** 动画类型："fade"：淡入淡出,"scale"：缩放,"popup"：弹出,"htranslate"：水平平移,"vtranslate"：垂直平移。

***

### 事件

* [onLoad](https://github.com/drawapp8/cantk/wiki/event_onload_zh)

* [onUnload](https://github.com/drawapp8/cantk/wiki/event_onunload_zh)

* [onOpen](https://github.com/drawapp8/cantk/wiki/event_onopen_zh)

* [onBeforeOpen](https://github.com/drawapp8/cantk/wiki/event_onbeforeopen_zh)

* [onClose](https://github.com/drawapp8/cantk/wiki/event_onclose_zh)

* [onSwitchToBack](https://github.com/drawapp8/cantk/wiki/event_onswitchtoback_zh)

* [onSwitchToFront](https://github.com/drawapp8/cantk/wiki/event_onswitchtofront_zh)

* [onKeyDown](https://github.com/drawapp8/cantk/wiki/event_onkeydown_zh)

* [onKeyUp](https://github.com/drawapp8/cantk/wiki/event_onkeyup_zh)

* [onGesture](https://github.com/drawapp8/cantk/wiki/event_ongesture_zh)


###参考链接

* [如何在窗口间传递参数](https://github.com/drawapp8/cantk/wiki/%E5%A6%82%E4%BD%95%E4%BC%A0%E9%80%92%E5%8F%82%E6%95%B0%E7%BB%99%E6%96%B0%E7%AA%97%E5%8F%A3)