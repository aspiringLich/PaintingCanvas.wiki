# Program Structure

Every single program using this library extends [App](https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html). Most of the methods defined in there you don't need to worry about except `render()` and `setup()`. 

`render()` runs once every frame and is optional. It's a little more tricky to do anything cool, so it is optional to define and only necessary if you want per-frame control over what gets shown on the screen.

`setup()` runs once, and runs separately from the rendering. It's easier to make things happen in here as they happen sequentially, despite the name there is nothing that means this has to be used as a `setup()` function, and it is only named that because it is run once at the beginning.
 

## Minimal Example Program
```java
import paintingcanvas.painter.App;

public class ExampleApp extends App {
    public static void main(String[] args) {
        new ExampleApp().run();
    }

    @Override
    protected void setup() {
        Circle circle = new Circle(100, 100, 40).colorTo(Color.RED);
    }
}
```
