简单用法
```
var newImage = this.dupChild("image");
newImage.setPosition(10, 10);
```

复制子对象，然后移到其它控件中。
```
var win = this.getWindow();

var newImage = win.dupChild("image");
newImage.remove(false, true);
newImage.setPosition(0, 0);
win.find("ball").addChild(newImage);
```