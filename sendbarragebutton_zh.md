发送弹幕，只在欧拉游戏盒子中有效。使用时需要在本按钮的onClick事件中填写游戏分数：
```
//Please Set The Score At Here
var score = 0;

if(window.cantkRTV8) {
    if(window.Hola) {
        window.Hola.Barrage.send(this.gameType, score);
    }
    else {
        console.log("window.Hola Is Not Defined")
    }
}
```