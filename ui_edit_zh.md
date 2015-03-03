### 概述
**UIEdit** 用来实现单行编辑器。
* **父类：** [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement%E4%B8%AD%E6%96%87%E6%8E%A5%E5%8F%A3%E6%8F%8F%E8%BF%B0)
* **已知直接子类：** 无

------------
### 属性
* **text** 当前显示的文本内容
* **inputType** 输入类型，当前支持文本、电话号码、邮件、URL、密码、数字、搜索，不容的输入类型会文本会有不同的展现。
* **leftMargin** 左边距
* **rightMargin** 右边距

------------
### 方法
* **setText(text, notTriggerChanged)** text表示输入内容，notTriggerChanged表示是否触发onChanged事件。

### 事件
* **onClick**
* **onChanged**
* **onChanging**
* **onFocusIn**
* **onFocusOut**

### 示例
[UIEdit示例](http://osgames.duapp.com/gamebuilder.php?appid=osgames1-281423019600139)