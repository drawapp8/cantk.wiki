* **onOnUpdateTransform()** This event is triggered before element painting, you can update the transformation or style of the element to get different UI style/effects.

For example, we set text color to "Gold" when pointer down.
```
this.style.textColor = this.pointerDown ? "Gold" : "Black";
```

Generally, you can change the following attributes of element:

* rotation
* scale
* offsetX
* offsetY
* opacitiy
* style
