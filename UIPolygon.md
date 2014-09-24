UIPolygon is the polygon shape in physics. It can be visible or invisible at run time, generally it is visible when it works as a sprite; it is invisible when it is placed into a sprite. You can set its physicas attributes: friction, restitution, density, and etc. 

Polygon shapes are solid convex polygons. A polygon is convex when all line segments connecting two points in the interior do not cross any edge of the polygon. Polygons are solid and never hollow. A polygon must have 3 or more vertices(less six).

You must create polygons with a counter clockwise winding (CCW). We must be careful because the notion of CCW is with respect to a right-handed coordinate system with the z-axis pointing out of the plane. This might turn out to be clockwise on your screen, depending on your coordinate system conventions.

It is a subclass of [UIElement](https://github.com/drawapp8/cantk/wiki/UIElement).

## Events

***

* **[onClick](https://github.com/drawapp8/cantk/wiki/event-onclick)** 
* **[onBeginContact](https://github.com/drawapp8/cantk/wiki/event-onbegincontact)** 
* **[onEndContact](https://github.com/drawapp8/cantk/wiki/event-onendcontact)** 
* **[onMoved](https://github.com/drawapp8/cantk/wiki/event-onmoved)** 

## Screenshots

***

![1](https://raw.githubusercontent.com/wiki/drawapp8/cantk/screenshots/english/ui-polygon.png)