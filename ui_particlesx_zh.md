## 粒子产生器

> 支持`plist`文件格式，兼容cocos2d-html5粒子系统资源文件。在线粒子编辑器：[particleeditor](http://onebyonedesign.com/flash/particleeditor/)。轻易做出高大上的粒子特效。

### API

**发射粒子**

once: 

+ true:  发射一次
+ false: 循环发射
``` javascript
UIParticlesX.prototype.emit = function(once) {
//...
}

```
---
**重新开始发射粒子**
``` javascript
UIParticlesX.prototype.start = function() {
//...
}
```
---
**停止发射粒子**
``` javascript
UIParticlesX.prototype.stop = function() {
//...
}
```
> 停止发射粒子，现有的粒子不会马上消失。

---

**暂停粒子特效**
``` javascript
UIParticlesX.prototype.pause = function() {
//...
}
```
>特效会停滞在当前时刻。

---

**恢复粒子特效**
``` javascript
UIParticlesX.prototype.resume = function() {
//...
}
```
>特效从停滞时刻接着往下做变换。

---

**notice**

*图片资源文件与数据文件名前缀必须相同，否则会导致读取不到图片文件。*

**live demo**

[TangIDE particles](http://www.tangide.com/apprun.html?appid=previewwechat%E6%9E%97%E6%99%A8-191447913786394)

