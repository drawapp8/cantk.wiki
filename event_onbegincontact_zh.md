### 描述
* **onBeginContact(body)** 两个刚体碰撞到一起时，会触发onBeginContact事件。
 + **body** 是碰撞当前刚体的刚体。通过body.element可以获取body对应的控件。

### 示例

碰撞到金币时，移除金币。
```
if(body.element.name === "ui-coin") {
    body.element.remove(true);
}
```
