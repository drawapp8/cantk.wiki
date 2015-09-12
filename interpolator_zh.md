插值算法通常用来控制动画的加速度，使用非常广泛，CanTK目前支持的插值器有：

* 1.'linear' 匀速。简写为'l'
* 2.'bounce' 反弹。简写为'b'
* 3.'accelerate' 加速 。简写为'a'
* 4.'decelerate' 减速(缺省)。简写为'd'
* 5.'accelerate-decelerate' 先加速后减速。简写为'ad'

使用时调用AnimationFactory.createInterpolator来创建，如下面代码创建一个加速插值器：

```
var aI = AnimationFactory.createInterpolator('accelerate');
```
