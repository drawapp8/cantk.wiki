### 描述
UIParticles 粒子产生器。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***

### 属性

* **paused**  是否处于暂停状态。

* **autoEmit**  是否自动发射。如果为false，需要手工调用emit。

***

### 成员函数

* **start()** 
>启动粒子产生器，除非调用了stop，一般不需手工调用它。如果对已经启动的粒子编辑器调用该接口，系统会清空当前粒子编辑器状态，并重新生成。

* **stop()** 停止。
>调用该接口，粒子发射器将不再发射新的粒子，已经发射的粒子会随着生命周期的结束而消失。

* **pause()** 暂停。
>调用该接口，相当于一个时间停滞的效果，粒子发射器将暂停发射新的粒子，已经发射的粒子停留在该时刻的状态。

* **resume()** 
>恢复粒子发射、更新粒子状态。

* **emit(once)** 发射粒子。
  + **once** 是否只发射一次。


### Demo
``` javascript
//暂停粒子
var me = this;
var win = this.getWindow();
win.find("ui-particles-general").pause();
```

``` javascript
//恢复粒子编辑器
var me = this;
var win = this.getWindow();
win.find("ui-particles-general").resume();
```

``` javascript
//启动粒子编辑器
var me = this;
var win = this.getWindow();
win.find("ui-particles-general").start();
```

``` javascript
//启动粒子编辑器,发射一次
var me = this;
var win = this.getWindow();
win.find("ui-particles-general").emit(true);
```

``` javascript
//停止粒子编辑器
var me = this;
var win = this.getWindow();
win.find("ui-particles-general").stop();
```
---
**系统在载入粒子配置的文件的时候，默认读取配置文件内指定的图片名称，该图片必须和配置文件在同一目录下。**

在线 [Particle Demo](http://www.tangide.com/apprun.html?appid=previewqq%E6%9E%97%E6%99%A8-721451296170210)