### 概述
UIWindowManager 管理着所有窗口，并提供管理窗口的函数，如打开和关闭窗口。但通常您并不需要直接调用窗口管理器的函数，因为这些函数已经封装到[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)了，在事件处理程序中，通过this直接去访问这些函数就行了。

它是[UIFrames](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_frames_zh)的子类。