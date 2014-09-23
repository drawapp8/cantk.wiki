UIScene is a normal window for game scene, you can enable physics, and set physicas attributes at here. 


It is a subclass of [UINormalWindow](https://github.com/drawapp8/cantk/wiki/UINormalWindow).

## Methods

***

* **setOffset(xOffset, yOffset)** You can call this function to scroll the scene(only if its virtual size is bigger than real size).

* **replay()** When game over, you can call this function to reset scene and recreate physics.

* **toMeter(pixel)** Convert pixel to meter.

* **toPixel(meter)** Convert meter to pixel.

## Events

***

