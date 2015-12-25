###配置参数步骤

1、往窗口中拖一个UISettings控件。

![](https://github.com/drawapp8/cantk/wiki/screenshots/chinese/config_settings_1.png)

2、选中该控件，查看特有属性标签，点击"管理设置..."按钮

![](https://github.com/drawapp8/cantk/wiki/screenshots/chinese/config_settings_2.png)

3、在弹出的对话框中，点击"增加"按钮

![](https://github.com/drawapp8/cantk/wiki/screenshots/chinese/config_settings_3.png)

4、在弹出的配置菜单中，编辑好你的参数，然后点击"确定"。 在这个界面中："名称"是程序你里面需要使用到的字符串，"显示名称"是显示在IDE上的名称，"缺省值"是默认的值，"范围"可以配置为全局的，或者作用与当前场景。

![](https://github.com/drawapp8/cantk/wiki/screenshots/chinese/config_settings_4.png)

5、添加好所有的配置参数之后，点击确定。

![](https://github.com/drawapp8/cantk/wiki//screenshots/chinese/config_settings_5.png)

6、然后，你可以看到你刚刚配置的参数已经显示在特有属性中，你可以像编辑一般特有属性一样编辑它们。当然你也可以在代码里面获取和修改这些配置，参考下方的示例。

![](https://github.com/drawapp8/cantk/wiki/screenshots/chinese/config_settings_6.png)

---------------------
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