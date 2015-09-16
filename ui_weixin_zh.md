### 描述
UIWeiXin是微信设置控件，配置成功后可以调用微信[JSAPI](http://mp.weixin.qq.com/wiki/7/aaa137b55fb2e0456bf8dd9148dd613f.html)

在如果直接发布在TangIDE上，不需要设置配置文件URL。导出到自己的服务器上，需要提供自己的配置文件URL。

它是[UIElement](https://github.com/os-games-html5/gamebuilder-doc/wiki/ui_element_zh)的子类。

***

***

### 成员函数

* **setShareTitle(title)** 分享链接的标题。
  + ***title* 分享链接的标题(缺省使用游戏的名称)。

* **setShareDesc(desc)** 设置分享链接的详细说明，比如分享当前玩家的分数。
  + ***desc* 分享链接的详细说明(缺省使用游戏的描述信息)。

* **setShareLink(link)** 设置分享的链接。
  + ***link* 设置分享的链接(缺省使用当前链接)。

* **setShareImage(image)** 设置分享链接的图标(URL)。
  + ***image* 分享链接的图标(URL)(缺省使用当前游戏的图标)。



使用自己的配置文件URL请参考：https://github.com/drawapp8/GameWiki/wiki/Wechat-JSSDK-wiki