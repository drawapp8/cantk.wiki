#### Linux下phonegap编译APK

**1.加入android sdk的PATH**
```
export PATH=$PATH:/work/android-sdk-linux/tools
```

**2.加入jdk的PATH**
```
export PATH=$PATH:/work/tools/jdk1.8.0_25/bin
```

**3.安装phonegap和phonegap插件管理器**
```
npm install -g phonegap
npm install -g plugman
```

**4.创建项目并编译**
```
phonegap create my-app
cd my-app
phonegap run android
```

**5.查找需要的插件(可选，下面查找udp插件)**
```
plugman search udp
```

**6.安装需要的插件(可选，下面安装udp插件)**
```
phonegap plugin add org.chromium.sockets.udp
```

附：
[Phonegap Plugins](http://plugins.cordova.io)