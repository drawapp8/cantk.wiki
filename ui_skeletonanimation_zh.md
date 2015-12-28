### 概述
UISkeleton 是骨骼动画，目前支持[DragonBones](https://github.com/DragonBones)和[Spine](https://github.com/EsotericSoftware/spine-runtimes)两种格式。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***
### 属性

* **skeletonJsonURL** 描述骨骼的JSON URL。

* **textureJsonURL** 描述骨骼纹理的JSON URL。注意：DragonBones使用自己的格式，直接导出即可。Spine需要使用与Texture Packer的Json Hash兼容格式(不支持旋转)。

* **textureURL** 骨骼纹理的URL。

* **animationNames** 可选的动画名称

* **animationName** 当前播放的动画名称

* ****

### 成员函数。

* **play(animationName, repeatTimes, onDone, onOneCycle, useFadeIn)** 播放指定名称动画。
 + **animationName** 动作名称。
 + **repeatTimes** 播放次数。
 + **onDone** 完成时的回调。
 + **onOneCycle** 每次动作完成时的回调。
 + **useFadeIn** 是否启用fade in。

* **pause()** 暂停。
> 动画停滞在当前时刻。

* **resume()** 恢复。
> 动画从停滞时刻恢复运动。

* **reload()** 重新载入。
>重新加载动画数据。

* **setScale(animationScale)** 
>设置缩放比例，主要用于控制动画的大小，建议不要把动画设置成太大。

* **getDuration(animaName)** 
>获取指定动作的时长。

* **setSkin(skinName)** 
>设置皮肤的名称。

* **getSkin()** 
>获取当前皮肤的名称。

* **getSkins()** 
>获取全部皮肤的名称(返回数组)。

* **setTimeScale(animTimeScale)** 
>设置时间缩放比例, 小于1变慢，大于1变快。

***

### 事件

* **[onClick](https://github.com/drawapp8/cantk/wiki/event_onclick_zh)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event_onupdatetransform_zh)** 
* **[onDoubleClick](https://github.com/drawapp8/cantk/wiki/event_ondoubleclick_zh)** 
* **[onLoadDone](https://github.com/drawapp8/cantk/wiki/event_onloaddone_zh)**
* **[Promise组织多个动画播放](https://github.com/drawapp8/cantk/wiki/CanTK%E6%94%AF%E6%8C%81Promise-API)**

***