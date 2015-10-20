分享按钮。需要在onClick事件中填写分享信息：
```
var shareInfo = {}; 
var appInfo = this.getAppInfo();

//Change The Following Content As You Want
shareInfo.title = appInfo.appname;
shareInfo.desc = appInfo.appdesc;
shareInfo.link = location.href;
shareInfo.appIcon = ResLoader.toAbsURL(appInfo.appIcon);

if(window.cantkRTV8) {
    if(window.Hola) {
        window.Hola.share(shareInfo.title, shareInfo.desc, shareInfo.link, shareInfo.appIcon);
    }
    else {
        console.log("window.Hola Is Not Defined")
    }
}else if(isWeiXin()) {
    this.openWindow("ui-dialog-weixin-share-general", 	null, false, shareInfo);  
}
else {
    this.openWindow("ui-dialog-share-general", 	null, false, shareInfo);    
}
```

