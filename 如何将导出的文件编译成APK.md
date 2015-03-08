#### Linux下phonegap编译APK

下面以一个UDPDemo为例，介绍Linux下phonegap编译APK的全过程

**0.安装必要的软件包**

ant npm java android-sdk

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
phonegap create UDPDemo "com.tangide.udpdemo" "UDP Demo"
cd UDPDemo
phonegap build android -d
```

**5.查找需要的插件(可选，下面查找udp插件)**
```
plugman search udp
```

**6.安装需要的插件(可选，下面安装udp插件)**
```
phonegap plugin add in.girish.datagram
```

**7.导出用appbuilder开发的工程，放到www目录下然后编译**
```
cd www/
rm * -rf
unzip /home/lixianjing/下载/osgames1.zip
cd -
phonegap build android -d
```

注：phonegap版本4.2.0-0.24.2，build时会在插件js前面再加一层包装，导致无法调用。如果无法调用，对比一下插件编译前后两个文件,如果有问题请做适当修改：
```
./platforms/android/assets/www/plugins/in.girish.datagram/www/datagram.js
./plugins/in.girish.datagram/www/datagram.js
```

**参考资料：**
[Phonegap Plugins](http://plugins.cordova.io)

[Phonegap Command Line](http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-line%20Interface)

[Phonegap Demos For CanTK](https://github.com/drawapp8/phonegap-demos)