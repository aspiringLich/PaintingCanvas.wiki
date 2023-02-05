
## Minimal Example Program

```java
import paintingcanvas.Canvas;
import paintingcanvas.drawable.Circle;

public class ExampleApp {
    public static void main(String[] args) {
        Canvas canvas = new Canvas(1000, 600, "canvas");
        
        Circle c = new Circle(100, 100, 50, new Color(0, 255, 0));
        c.colorTo(255, 0, 0, 3);
    }
}
```

<!-- LINKS -->
