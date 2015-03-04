###描述
UIDistanceJoint用来约束两个刚体之间的距离，UIDistanceJoint指定一个距离，然后将第一个锚点连接到刚体1，第二个锚点连接到刚体2。那这两个刚体的两个锚点之间的距离将会被约束，
UIDistanceJoint可以调节两个参数:频率(frequency)和阻尼率(damping ratio)，通过调节这两个常量来取得柔软的效果。想象一下谐波震荡器中的频率(像琴弦一样)。频率以赫兹(Hertz)为单位。通常频率应该比半个时间步长要短。所以如果你的时间步长是60Hz，那么距离连接器的频率应该小于30Hz。原因是由奈奎斯特频率(Nyquist frequency)有关。

阻尼率属于无单位量纲(non-dimensional)并且通常在0到1之间，但是可以更大。1是阻尼的临界值(此时无震荡)。

UIDistanceJoint是 UIElement 的一个子类。

更多信息请参阅[distancejoint](http://bacon2d.com/docs/qml-bacon2d-distancejoint.html)

###示例
[UIDistanceJoint示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=UIDistanceJoint)