Hola SDK
------------
**注：时间单位为毫秒。**

### 统计API(开发者需要自己调用下列函数)

* **HolaSDK.gameStarted(level)** 游戏开始时调用此函数。

* **HolaSDK.gamePaused()** 游戏暂停时调用此函数。

* **HolaSDK.gameResumed()** 游戏恢复时调用此函数。

* **HolaSDK.gameOver(score, level, duration)** 游戏结束时调用此函数。
 + **score** 当前分数。
 + **level** 当前游戏关卡。
 + **duration** 游戏时间。

* **HolaSDK.ping(score, level, duration)** 更新游戏状态。
 + **score** 当前分数。
 + **level** 当前游戏关卡。
 + **duration** 游戏时间。

### 退出游戏
* **HolaSDK.exit()** 退出游戏，返回游戏大厅。

### 事件API(开发者根据需要注册下列事件)

* **HolaSDK.whenPaused(callback)** 注册暂停事件的回调函数。

* **HolaSDK.whenResumed(callback)** 注册恢复事件的回调函数。

* **HolaSDK.whenRestarted(callback)** 注册重玩事件的回调函数。游戏盒子上的Replay按钮被按下。

### 广告API(一般使用广告控件即可)

* **HolaSDK.showAd(placementID, placementType, impressionTime, closable)** 显示广告。

* **HolaSDK.closeAd()** 关闭广告。

### 分享API(一般使用分享控件即可)

* **HolaSDK.share(title, description, link, icon)** 分享。

### 弹幕API(一般使用弹幕控件即可)

* **HolaSDK.sendBarrage(score, level, duration)** 发送弹幕。















