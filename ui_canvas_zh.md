UICanvas提供一张画布给开发者，开发者在onPaint事件中进行绘制，onPaint事件的参数canvas2dCtx是[HTML5 Canvas 2d context](http://www.w3.org/TR/2dcontext/)。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### Events

* **[onPaint](https://github.com/drawapp8/cantk/wiki/event_onpaint_zh)** 
* **[onClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onclick_zh)** 
* **[onPointerDown](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onpointerdown_zh)** 
* **[onPointerMove](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onpointermove_zh)** 
* **[onPointerUp](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onpointerup_zh)** 
* **[onKeyDown](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onkeydown_zh)** 
* **[onKeyUp](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onkeyup_zh)** 
* **[onLongPress](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onlongpress_zh)** 
* **[onDoubleClick](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_ondoubleclick_zh)** 

### 示例

```
var x = this.w >> 2;
var y = this.h >> 2;
var w = this.w >> 1;
var h = this.h >> 1;
var ctx = canvas2dCtx;

ctx.lineWidth = 2;
ctx.strokeStyle = "Green";
ctx.rect(x, y, w, h);
ctx.stroke();
```

### 参考
* 1. http://www.html5canvastutorials.com/tutorials/html5-canvas-element/
