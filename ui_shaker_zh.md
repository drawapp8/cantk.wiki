### 描述
UIShaker 振动器。在启用时让所在的父控件(通常是场景)按指定参数振动。

它是[UIElement](https://github.com/drawapp8/cantk/wiki/ui_element_zh)的子类。

***

### 成员函数

* **setEnable(enable)** 启用振动。注：振动完成后自动进入禁用状态。

* **setAmplitudeX(value)** 设置水平方向上的振幅，value为正向先向下动，为负向先向上动。

* **setAmplitudeY(value)** 设置垂直方向上的振幅，value为正向先向右动，为负向先向左动。

* **setDuration(value)** 设置振动持续的时间。

* **setTimes(value)** 设置振动往返的次数。

------------

### 示例

```javascript
var me = this;
var win = this.getWindow();

var shaker = win.find("ui-shaker-general");
shaker.setAmplitudeX(10);
shaker.setAmplitudeY(10);
shaker.setDuration(300);
shaker.setTimes(5);
shaker.setEnable(true);
```
