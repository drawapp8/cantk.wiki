
简单示例：
```
var me = this;
var win = this.getWindow();

var config = {xStart:0, xEnd:300};
win.find("ui-sprite-general").animate(config);
```

连续播放多个动画：
```
var config1 = {xStart:100, yStart:100, xEnd:200, yEnd:200, duration:1000, interpolator:"linear"};
var config2 = {xStart:200, yStart:200, xEnd:100, yEnd:600, duration:1000, interpolator:"linear"};
config1.next = config2;
this.animate(config1);
```

完成时播放另外一个动画：
```
var me = this;
var win = this.getWindow();
var tree = win.find("tree");
var config = {xStart:100, xEnd:300};
config.onDone = function() {
    this.animate({xEnd:config.xStart, xStart:config.xEnd});
}
tree.animate(config);
```

------------
###参考文档
[如何配置animate参数](https://github.com/drawapp8/cantk/wiki/animation_config_zh)