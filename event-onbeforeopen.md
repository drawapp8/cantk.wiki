* **onBeforeOpen(initData)** This event is triggered before a window/dialog open.
  * *initData*  The init data for the window, passed from openWindow function.

For example:

1. Open the window:
```
this.openWindow("win-test", 
	function (retCode) {console.log("window closed.");}, false, "It is the title");
```

2. Handle the onOpen event:
```
console.log(initData);
```