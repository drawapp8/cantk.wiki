开发者使用TandIDE开发游戏的时候，可以为每个控件设置多个“可选”的背景图片。例如：

    "images": {
		"display": 0,
		"option_image_0": "cantk-game/assets/images/fire_1.png",
		"option_image_1": "cantk-game/assets/images/fire_2.png",
		"option_image_2": "cantk-game/assets/images/fire_3.png",
		"option_image_3": "cantk-game/assets/images/fire_4.png",
		"option_image_4": "cantk-game/assets/images/fire_5.png",
		"option_image_5": "cantk-game/assets/images/fire_6.png"
    },

这些可选的图片会在游戏开始前预加载好，开发者就可以在运行时调用动态的切换背景图。

开发者一般调用setBgImage(src)来更改控件的背景图，setBgImage是setImage的封装，相当于，setImage(UIElement.IMAGE_DEFAULT, src);
   
通常setBgImage(src)的参数src有以下几种调用方式：

### src的类型是number
    显示"option_image_"+src为key的图片，作为控件背景图片。

### src的类型是string
    则将src视为图片链接，并从网络上获取这张图片作为控件背景图片，

### src的类型为image对象
    则将src设置为图片控件背景图片

### src的类型为WImage对象
    则将WImage对应的图片作为控件背景图片

   设置为“可选”的图片都会预加载，因此强烈建议开发者使用这种方式来配置程序图片，而不建议开发者在运行时设置绝对URL的方式来显示图片，因为这些图片无法被引擎探测从而无法预加载。
