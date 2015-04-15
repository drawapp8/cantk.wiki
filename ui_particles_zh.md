### 描述
UIParticles 粒子产生器。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### 属性

* **paused**  是否处于暂停状态。

* **autoEmit**  是否自动发射。如果为false，需要手工调用emit。

***

### 成员函数

* **start()** 启动粒子产生器，除非调用了stop，一般不需手工调用它。

* **stop()** 停止。

* **pause()** 暂停。

* **resume()** 恢复。

* **emit(once)** 发射粒子。
  + **once** 是否只发射一次。

```
this.find("ui-particles").emit(true);
```
