### 描述
* **onBeginContact(body, contact)** 两个刚体碰撞到一起时，会触发onBeginContact事件。
 + **body** 是碰撞当前刚体的刚体。通过body.element可以获取body对应的控件。
 + **contact** 碰撞信息，如碰撞的具体位置。

### 示例

碰撞到金币时，移除金币。
```
if(body.element.name === "ui-coin") {
    body.element.remove(true);
}
```

参考：

[box2d手册](http://www.box2dflash.org/docs/2.1a/reference/)