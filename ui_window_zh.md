### 概述
UIWindow是普通窗口和对话框的基类。普通窗口覆盖整个窗口管理器，后面的窗口不会显示，而对话框则通常只占据窗口管理器的一部分。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### 成员函数

* **setAnimHint(animHint)** 设置窗口入场/出场动画。
 + **animHint** 动画类型："fade"：淡入淡出,"scale"：缩放,"popup"：弹出,"htranslate"：水平平移,"vtranslate"：垂直平移。

***

### 事件

* [onLoad](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onload_zh)

* [onUnload](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onunload_zh)

* [onOpen](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onopen_zh)

* [onBeforeOpen](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onbeforeopen_zh)

* [onClose](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclose_zh)

* [onSwitchToBack](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onswitchtoback_zh)

* [onSwitchToFront](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onswitchtofront_zh)

* [onKeyDown](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onkeydown_zh)

* [onKeyUp](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onkeyup_zh)

* [onGesture](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_ongesture_zh)