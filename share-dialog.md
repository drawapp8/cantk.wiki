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
