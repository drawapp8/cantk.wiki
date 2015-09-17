* 1.在游戏中放一个分享对话框。

* 2.在适当的时候打开分享对话框，并传入分享的参数。

```
var shareInfo = {
    title:"保卫地球",//可选
    desc:"我在保卫地球游戏中战胜了95%的对手，你也来挑战一下吧",
    link:location.href
};

this.openWindow("ui-dialog-share-general", null, false, shareInfo);

```

注：微信里的分享是通过微信菜单进行的，为了兼容微信，可以用如下方法进行处理：
```
if(isWeiXin()) {
    this.openWindow("win-weixin-share-tips", null, false, null);
}
else {
    this.openWindow("ui-dialog-share-general", null, false, shareInfo);
}
```
