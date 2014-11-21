UIFrameAnimation is frame animation, it is a set of images played in turn. like UISprite, you can set its physicas attributes: shape, density, and etc. 

It supports json spritesheet created with [TexturePacker](https://www.codeandweb.com/texturepacker),  the URL must like this: http://gamebuilder.duapp.com/cantk-game/assets/spritesheet/sample.json#image1.png, the json URL and image name seperated with a '#'.

It is a subclass of [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement).

## Methods

***

* **gotoAndPlay(startFrame, endFrame, repeatTimes, onDone, onOneCycle)** Play the images in given range, after repeatTimes times, it will call onDone, for each cycle it will call onOneCycle.

* **play(groupName, repeatTimes, onDone, onOneCycle)** Play the images of groupName, after repeatTimes times, it will call onDone, for each cycle it will call onOneCycle.

* **setFrameRate(frameRate)** Set frame rate.

## Events

***

* **[onClick](https://github.com/drawapp8/cantk/wiki/event-onclick)** 
* **[onUpdateTransform](https://github.com/drawapp8/cantk/wiki/event-onupdatetransform)** 
* **[onBeginContact](https://github.com/drawapp8/cantk/wiki/event-onbegincontact)** 
* **[onEndContact](https://github.com/drawapp8/cantk/wiki/event-onendcontact)** 
* **[onPointerDown](https://github.com/drawapp8/cantk/wiki/event-onpointerdown)** 
* **[onPointerMove](https://github.com/drawapp8/cantk/wiki/event-onpointermove)** 
* **[onPointerUp](https://github.com/drawapp8/cantk/wiki/event-onpointerup)** 
* **[onDoubleClick](https://github.com/drawapp8/cantk/wiki/event-ondoubleclick)** 
* **[onMoved](https://github.com/drawapp8/cantk/wiki/event-onmoved)** 

## Screenshots

***

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-frame-animation.png)