UIElement is the base class of all UI controls.

**Any attributes.methods not listed here maybe changed in future, access them is at your own risk!**

***

## Attributes
***

* **x**  The x position of the element in its parent.

* **y**  The y position of the element in its parent.

* **w**  The width of the element.

* **h**  The height of the element.

* **type**  The type of the element. (readonly)

* **name**  The name of the element.

* **style**  The style of the element. See [Style](https://github.com/drawapp8/cantk/wiki/style)

* **scale**  The scale of the element.

* **rotation**  The rotation of the element.

* **opacity**  The opacity(alpha) of the element.

* **children**  The children of the element.

* **parentShape**  The parent of the element.

## Methods

***

* **setText**  Set the text content of the element.

* **getText**  Get the text content of the element.

* **setValue**  Set the value of the element. For most elements, its value is its text content.

* **getValue**  Get the value of the element.

* **setName**  Set the name of the element. The name can be used to find an element by call the method findChildByName.

* **getName**  Get the name of the element.

* **postRedraw**  Request the system to redraw and update UI.
  * *rect*  The rectangle that need to be updated.

* **addChild**  Add an element into this element as a child.
  * *child*  The element to add.

* **removeChild**  Remove an element from the children array.
  * *child*  The element to remove.

* **openWindow**  Open a new window.
  * *name*  The name of new window.
  * *onWindowClose*  Callback function, it will be called when new window closed.
  * *closeCurrent*  If close current window before open new window.
  * *initData*  The init data for new window, you can get it in the event onOpen/onBeforeOpen Event of window.

Example:

To open the window named "win-bonus" in the onClick event handler of a button.
```
this.openWindow("win-bonus", 
	function (retInfo) {console.log("window closed.");});
```

* **closeWindow**  Close current window.
  * *retInfo*  The parameter will be passed to callback function of onWindowClose specified when openWindow.

Example:

To close current window in the onClick event handler of a button.
```
var retCode = 0;
this.closeWindow(retCode);
```

## Events
***

* **onClick**  Click event for the element, it will trigger twice, one before children, one after children.
  * *point*  The clicked position.
  * *beforeChild*  true if called before children, false if called after children.

