PaintingCanvas has _many_ different shapes including, [Text][text], [Rectangle][rect], and [Circle][circle].
These shapes are all subclasses of [SimpleElement][element], meaning they all have some common methods.
In this page we will go over these common methods, and how to use them.

## Adding Shapes to the Canvas

Before we can modify the shapes, we first need to add them to the canvas.
This is done automatically when you create a new shape with its [constructor][constructor].
Lets see how to use all of the built-in shapes:

> ![badge-info][badge-info]<br>
> The following code in in the [setup][setup] function

```java
// Create a new rectangle at (100, 100) with a width of 20 and a height of 30
Rectangle rect = new Rectangle(100, 100, 20, 30);

// Create a new circle at (200, 200) with a radius of 50
Circle circle = new Circle(100, 100, 50);

// Create a new ellipse at (100, 100) with a width of 20 and a height of 30
Ellipse ellipse = new Ellipse(100, 100, 20, 30);

// Create a new text element at (100, 100) with the text "Hello World"
// The default font is 30pt Comic Sans MS (your welcome)
Text text = new Text(100, 100, "Hello World");

// Create a new polygon at (100, 100)
// The first int array is the x coordinates of the points, and the second is the y coordinates
Polygon polygon = new Polygon(100, 100, new int[] {0, 10, 20}, new int[] {0, 10, 0});

// Create a new square at (100, 100) with a side length of 20
Square square = new Square(100, 100, 20);

// Create a new triangle at (100, 100) with a width of 20 and a height of 30
Triangle triangle = new Triangle(100, 100, 20, 30);
```

## Modifying Shapes

Once we have added the shapes to the canvas, we can modify them.
Through the use of the [Drawable][drawable] class, we can use the following methods:

| Method                                                                                                                                             | Description                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [animate()](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#animate()>)                               | Used for adding [animations][animations] to the element             |
| [getColor()](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#getColor()>)                             | Get the current color of an element as a [java.awt.Color][color]    |
| [setColor(int, int, int)](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#setColor(int,int,int)>)     | Set the color of the element with [RGB][rgb].                       |
| [setColor(int)](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#setColor(int)>)                       | Set the color of the element with an [8-bit RGB hex literal][hex].  |
| [setColor(java.awt.Color)](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#setColor(java.awt.Color)>) | Set the color of the element with the [java.awt.Color][color] class |
| [rotateTo](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#rotateTo(double)>)                         | Set an element's rotation to rotation°.                             |
| [rotate](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#rotate(double)>)                             | Rotate this element by rotation°.                                   |
| [show](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#show()>)                                       | Show the element.                                                   |
| [hide](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#hide()>)                                       | Hide the element.                                                   |
| [getX](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#getX()>)                                       | Get the X-position of the element.                                  |
| [getY](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#getY()>)                                       | Get the Y-position of the element.                                  |
| [setX](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#setX(int)>)                                    | Set the X-position of the element.                                  |
| [setY](<https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html#setY(int)>)                                    | Set the Y-position of the element.                                  |

(This list is incomplete and only shows the most important ones, please see the Drawable class for the full list)

Now let's look at some examples of how to use these methods:

```java
// We are using a rectangle for this example, but you can use any of the shapes listed above
Rectangle rect = new Rectangle(100, 100, 20, 30);

// Set the color of the rectangle to red using all three setColor methods
rect.setColor(255, 0, 0);
rect.setColor(0xFF0000);
rect.setColor(Color.RED);

// Rotate the rectangle to 45°
rect.rotateTo(45);

// Rotate the rectangle to 90° (45° + 45°)
rect.rotate(45);

// Hide the rectangle then show it again
// Note: You wont see the rectangle disappear because it is being shown again immediately
rect.hide();
rect.show();

// Move the rectangle to 10 pixels to the right and 20 pixels down
rect.setX(rect.getX() + 10);
rect.setY(rect.getY() + 20);
```

<!-- LINKS -->

[badge-info]: https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/info.svg "Info"
[text]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.Text.html
[rect]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.Rectangle.html
[circle]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.Circle.html
[drawable]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html
[constructor]: https://www.programiz.com/java-programming/constructors
[setup]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#setup()
[animations]: TODO
[color]: https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html
[rgb]: https://en.wikipedia.org/wiki/RGB_color_model
[hex]: https://en.wikipedia.org/wiki/RGB_color_model#Numeric_representations
