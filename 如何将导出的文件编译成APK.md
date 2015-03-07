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

附：
[Phonegap Plugins](http://plugins.cordova.io)