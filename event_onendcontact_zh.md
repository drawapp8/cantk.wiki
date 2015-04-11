### 描述
* **onEndContact(body)** 碰撞结束事件，所谓碰撞结束是指两个刚体碰撞在一起然后分离开的事件。在此事件触发前会触发[onBeginContact](https://github.com/os-games-html5/gamebuilder-doc/wiki/event_onbegincontact_zh)事件。只有在onBeginContact和onEndContact事件之间，两个刚体是接触在一起的。
 + **body** 被碰撞的刚体，可以通过body.element获取到该刚体控件。

###示例
[onEndContact示例](http://osgames.duapp.com/apprun.html?appid=osgames1-511425027246552&item=onEndContact)