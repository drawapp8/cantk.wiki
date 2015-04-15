### 描述
UIRevoluteJoint表示转动关节。你可以将刚体A和刚体B铆定在一起，或这将某刚体铆定在静态刚体/背景上。可以设置电机参数、 角度限制和其他参数。

它是 UIElement 的一个子类。

了解更多信息请参考Box2D文档[RevoluteJoint](http://bacon2d.com/docs/qml-bacon2d-revolutejoint.html)

------------
### 方法
* **setMotorSpeed(motorSpeed)** 设置马达的速度。
  + **motorSpeed** 速度。单位为幅度，正数顺时针转，负数逆时针转。

```
this.find("ui-motor-joint").setMotorSpeed(6);
```
* **getMotorSpeed()** 获取马达的速度。

### 示例
* [UIRevoluteJoint](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIRevoluteJoint)