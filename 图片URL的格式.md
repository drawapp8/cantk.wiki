CANTK里图片URL的支持四种格式：
* 1.普通URL格式。如：
```
http://www.tangide.com/cantk-game/assets/images/sprite.png
```

* 2.按行列拆分格式。如果一个图片是由多个大小**相同**的小图组成的，可以按行列拆分，通过序数使用里面的子图。如：
```
http://www.tangide.com/cantk-game/assets/images/sprite.png#r2c3i0
```
说明：r后跟图片的行数，c后跟图片的列数，i后跟序数。序数从0开始，直到(r乘c-1)。

* 3.自由拆分。如果一个图片是由多个大小**不相同**的小图组成的，可以指定子图的位置和大小。如：
```
http://www.tangide.com/cantk-game/assets/images/sprite.png#x10y10w60h60
```
说明：x后跟图片的X坐标，y后跟图片的X坐标，w后跟图片的宽度，h后跟图片的高度。

* 4.TexturePacker格式。TexturePacker提供了一种灵活的打包方式，CANTK支持TexturePacker的JSON Hash格式(目前不支持旋转)，TANGIDE的工具菜单中也有图片打包功能，生成兼容TexturePacker的JSON Hash格式。上传JSON文件和图片文件后，可以直接选择里面的子图。如：

```
http://www.tangide.com/test/hebing.json#icon.png
```

说明：子图的URL由JSON的URL通过#连接子图的名称。
