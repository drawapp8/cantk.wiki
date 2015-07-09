cantk是一套HTML5游戏引擎，它包括两大部分：一是游戏开发组件，包括场景，图片，骨骼动画，帧动画，几何变换动画，音乐，音效，粒子产生器和物理引擎等。二是UI组件，包括窗口，按钮，文本，菜单，列表，进度条，编辑器，单选/多选按钮，标签，选择器和各种布局控件等数十种控件，主要用于实现游戏中的设置，提示和道具选择界面等。

主要特色有：
* 0.开源。开放全部源码，可用于商业和非商业的环境。
* 1.功能强大。提供了HTML5游戏开发需要的常用组件。
* 2.使用方便。在Tangide中通过拖拽，设置属性，编写少量代码能开发一个游戏。
* 3.自动适配各种密度的屏幕。在不同屏幕密度的设置上加载不同的图片。
* 4.自动适配各种大小的屏幕。只需要设置一些参数，就能让游戏自动适配不同大小的屏幕。
* 5.能集成到现有流行的HTML5游戏引擎中，为它们提供强大的UI功能。目前支持cocos2d, panda.js, phaser.js, pixi.js。
* 6.扩展方便。可以通过继承或组合现有的组件创建新的组件，满足特殊情况下的需求。
* 7.支持流行的操作系统和平台：PC, iOS, android, windows phone, firefox, blackberry, tizen等。

cantk-runtime是一套HTML5游戏加速引擎。它基于OpenGL ES 2.0用C实现了HTML5 Canvas 2d中常用的绘图接口，让HTML5游戏直接使用设备的硬件加速功能，从而大幅提高HTML5游戏的渲染效率。同时也提供了兼容HTML5 Audio的游音乐/音效播放接口，弥补了HTML5 音频功能上的不足。

* 0.开源。开放全部源码，可用于商业和非商业的环境。
* 1.小巧。支持全部ABI的情况下，最小APK仅仅600K左右。
* 2.高效。用OpenGL ES 2.0 C API实现绘图操作，接近原生游戏引擎的性能。
* 3.强大。实现HTML5 Canvas 2D常用操作，让任何HTML5游戏引擎，只需少量适配代即可运行。
* 4.多平台支持。目前支持Android平台，以后逐步支持iOS, Tizen等其它移动平台。
* 5.遵循标准。PhoneGap是HTML5与Native混合编程的事实上的标准，cantk-runtime以PhoneGap插件形式提供，让你可使用数千计的PhoneGap插件。绘制API以标准的HTML5 Canvas 2D API方式提供，音乐和音效以兼容HTML5 Audio的方式提供。
* 6.支持所有HTML5 Canvas 2D游戏引擎。cantk-runtime并非为cantk专用，其它游戏引擎如egret.js, pixi.js, phaser.js, panda.js, egret.js, lufy.js, soya2d和其它基于有HTML5 Canvas 2D游戏引擎都可以在上面运行。

