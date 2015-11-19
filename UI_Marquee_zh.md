&nbsp;&nbsp;&nbsp;&nbsp;`UI-Marquee`的实现参照了`html`的[marquee](http://baike.baidu.com/link?url=5mu_vd_mBPA0xFnH8gv6D5V-ld1NmRit7-4qR4X-0SBx8oVPhuXG8MdeKoJzFjOHKenve5T3qKyHC5yEC8QVTq)标签。可以达到类似跑马灯的效果，目前支持文字的滚动。具体配置参数：

+ 1. 文字滚动方向(direction)
可选配置：
 - left: 从右到左
 - right:从左到右
 - up:   从下到上
 - down: 从上到下

---

+ 2. 滚动样式(behavior)
可选配置
 - scroll: 循环滚动
 - slide:  滚动一次
 - alternate: 在控件范围内来回滚动

> **如果配置了`loop`属性，滚动次数以`loop`为准。**

---

+ 3. 滚动次数(loop)
可选配置
 - -1/infinite: 无限循环
 - (n>0): 滚动指定次数,默认无限循环

---

+ 4. 每次滚动的最小时间间隔(scrolldelay)
单位：`ms`, 两次滚动的间隔必须大于该配置。在移动步长相等的情况下，`scrolldelay`越小，移动的越快。如果小于当前渲染的时间间隔则以渲染时间间隔为准。

---

+ 5. 最小移动步长(scrollamount)
单位：`px`, 具体指的是单位时间(scrolldelay)下滚动的距离。


---

**API**
+ 1. play(播放动画)
``` javascript
uiMarQuee.play({direction: 'down', hehavior: 'scroll', loop: 2}, function onDone() {
    console.debug('onDone');
}, function onStep() {
    console.debug('onStep');
    return true;
});
```

+ 2. restart(重新播放)
``` javascript
var win = this.getWindow();
var uiMarQuee = win.find("ui-marquee-general");
uiMarQuee.restart();
```

+ 3. pause(暂停播放)
``` javascript
var win = this.getWindow();
var uiMarQuee = win.find("ui-marquee-general");
uiMarQuee.pause();
```

+ 4. resume(恢复播放)
``` javascript
var win = this.getWindow();
var uiMarQuee = win.find("ui-marquee-general");
uiMarQuee.resume();
```
___

live demo:
[MarQueeDemo](http://www.tangide.com/apprun.html?appid=previewwechat%E6%9E%97%E6%99%A8-391446429666621)


