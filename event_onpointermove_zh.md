### 描述
* **onPointerMove(point, beforeChild)**  指针移动事件。注意：该事件在子控件处理之前和子控件处理之后分别触发一次。
  * *point*  指针位置。
  * *beforeChild*  true表示此次触发在子控件处理之前，false表示此次触发在子控件处理之后。

可以通过this.pointerDown变量来判断之前是否触发过PointerDown事件（即指针是否按下）。
