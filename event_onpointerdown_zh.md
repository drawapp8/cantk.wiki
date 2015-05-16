### 描述
* **onPointerDown(point, beforeChild)**  指针按下事件。注意：该事件在子控件处理之前和子控件处理之后分别触发一次。
  * *point*  指针位置。
  * *beforeChild*  true表示此次触发在子控件处理之前，false表示此次触发在子控件处理之后。

在子控件处理之后触发时：如果this.targetShape为空，表示没有任何子控件处理该事件，否则this.targetShape指向除了处理此事件的子控件。

###示例
* [onPointerMove示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=onPointerMove)