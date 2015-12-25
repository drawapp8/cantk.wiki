### 描述
UISettings 将游戏的设置独立出来，在IDE中提供一个可视化的界面，让游戏策划不需要程序配合，就可以修改这些数值来调节游戏的效果（使用时先用管理设置对话框中增加设置)。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

### 成员函数

* **getSetting (name)** 获取name设置对应的值。

* **setSetting (name, value)** 设置name设置对应的值。

-----------------
###示例
```javascript
var me = this;
var win = this.getWindow();

var settings = win.find("ui-settings-general");

var param1 = settings.getSetting("param1");
console.log(param1);

settings.setSetting("param1", 3);
param1 = settings.getSetting("param1");
console.log(param1);
```
-----------------
###参考资料
[如何使用UISettings配置游戏参数](https://github.com/drawapp8/cantk/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8UISettings%E9%85%8D%E7%BD%AE%E6%B8%B8%E6%88%8F%E5%8F%82%E6%95%B0)

