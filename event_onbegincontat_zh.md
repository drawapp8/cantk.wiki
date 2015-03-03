### 描述
* **onBeginContact(body)** 此方法仅仅对刚体有效，当刚体与其他刚体开始碰撞时会触发此事件。在此事件后，会触发[onEndContact](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onendcontact_zh)事件
 + **body** 被碰撞的刚体，你可以通过*body.element*获取该控件。

###示例
[onBeginContact示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=onBeginContact)