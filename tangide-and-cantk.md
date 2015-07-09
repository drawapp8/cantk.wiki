cantk
-------------------------------------

cantk是一套HTML5游戏引擎，它包括两大部分：一是游戏开发组件，包括场景，图片，骨骼动画，帧动画，几何变换动画，音乐，音效，粒子产生器和物理引擎等。二是UI组件，包括窗口，按钮，文本，菜单，列表，进度条，编辑器，单选/多选按钮，标签，选择器和各种布局控件等数十种控件，主要用于实现游戏中的设置，提示和道具选择界面等。

主要特色：
* 0.开源。开放全部源码，可用于商业和非商业的环境。
* 1.功能强大。提供了HTML5游戏开发需要的常用组件。
* 2.使用方便。在Tangide中通过拖拽，设置属性，编写少量代码能开发一个游戏。
* 3.自动适配各种密度的屏幕。在不同屏幕密度的设置上加载不同的图片。
* 4.自动适配各种大小的屏幕。只需要设置一些参数，就能让游戏自动适配不同大小的屏幕。
* 5.能集成到现有流行的HTML5游戏引擎中，为它们提供强大的UI功能。目前支持cocos2d, panda.js, phaser.js, pixi.js。
* 6.扩展方便。可以通过继承或组合现有的组件创建新的组件，满足特殊情况下的需求。
* 7.支持流行的操作系统和平台：PC, iOS, android, windows phone, firefox, blackberry, tizen等。

网址：https://github.com/drawapp8/cantk-runtime

cantk-runtime
-------------------------------------

cantk-runtime是一套HTML5游戏加速引擎。它基于OpenGL ES 2.0用C实现了HTML5 Canvas 2d中常用的绘图接口，让HTML5游戏直接使用设备的硬件加速功能，从而大幅提高HTML5游戏的渲染效率。同时也提供了兼容HTML5 Audio的游音乐/音效播放接口，弥补了HTML5 音频功能上的不足。

主要特色：
* 0.开源。开放全部源码，可用于商业和非商业的环境。
* 1.小巧。支持全部ABI的情况下，最小APK仅仅600K左右。
* 2.高效。用OpenGL ES 2.0 C API实现绘图操作，接近原生游戏引擎的性能。
* 3.强大。实现HTML5 Canvas 2D常用操作，让任何HTML5游戏引擎，只需少量适配代即可运行。
* 4.多平台支持。目前支持Android平台，以后逐步支持iOS, Tizen等其它移动平台。
* 5.遵循标准。PhoneGap是HTML5与Native混合编程的事实上的标准，cantk-runtime以PhoneGap插件形式提供，让你可使用数千计的PhoneGap插件。绘制API以标准的HTML5 Canvas 2D API方式提供，音乐和音效以兼容HTML5 Audio的方式提供。
* 6.支持所有HTML5 Canvas 2D游戏引擎。cantk-runtime并非为cantk专用，其它游戏引擎如egret.js, pixi.js, phaser.js, panda.js, egret.js, lufy.js, soya2d和其它基于有HTML5 Canvas 2D游戏引擎都可以在上面运行。

网址：https://github.com/drawapp8/cantk-runtime

tangide
-------------------------------------
tangide是一款在线开发HTML5的开发平台，tang是tangram的前缀，ide是Integrated development environment。

主要特色：

* 1.可视化的开发环境，快速生成游戏原型。
* 2.超强扩展性，一键生成新组件，满足不同情况的需要。
* 3.在线开发，打开浏览器即可使用，随时随地开发游戏。
* 4.一键发布到云端。扫瞄二维码即可分享到各种社交媒体。
* 5.引导式的编程，自动产生代码，让新手无需了解API也可以制作小游戏。
* 6.集成常用的工具，如图片拆分，图片合并和DATAURL产生等，帮助开发者搞定所有事情。
* 7.在线编译，无需安装任何SDK和开发工具，即可生成Android,iPhone和WindowsPhone的安装包。
* 8.和cantk深度融合，同时支持导出数据到cocos2d, panda.js, phaser.js和pixi.js等其它游戏引擎。
* 9.跨平台。基于HTML5 Canvas开发，支持Linux, Windows和Mac OS平台。
* 10.内置UI组件，游戏组件，物理引擎组件和SNS组件，打通游戏开发的各个环节。

网址：http://www.tangide.com/



