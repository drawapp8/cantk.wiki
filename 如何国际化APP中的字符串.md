* 1.在tangide的工具菜单中选择“提取字符串”，它会提取当前APP中用到的字符串，生成类似下面的文件locales.js：
```
var gStringsTableEn = {
	"ok": "ok"
};

var lang = Locales.getLanguageName();
if(lang === 'en' || lang === 'en-us'){
	webappSetLocaleStrings(gStringsTableEn);
}
```

* 2.比如现在要支持中文，把gStringsTableEn拷贝一份，翻译并注册它(其它语言同样处理，放在同一个文件中)：

```
var gStringsTableZh = {
	"ok": "确定"
};

var lang = Locales.getLanguageName();
if(lang === 'zh' || lang === 'zh-cn'){
	webappSetLocaleStrings(gStringsTableZh);
}
```

* 3.作为外部库引用上面的文件即可。

* 4.对于动态生成的字符串，可以通过webappGetText得到模版字符串，然后替换掉部分内容。
```
var str = webappGetText("Your Scores Is {score}");
str = str.replace(/{score}/, 100);
```