
# Animations

Now that you've got some graphics on the screen, you might want to make it a bit more dynamic. Lucky for you, 
there's a built in animation system that's simple™, easy™, and capable™.

| Animation Methods                                      | Description                                                                                                                                                                                        |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`colorTo(int r, int g, int b)`][colorTo(int,int,int)] | Returns an animation that fades from an element's current color, to the defined one using [RGB][rgb] to define the color                                                                           |
| [`colorTo(int hex)`][colorTo(int)]                     | Returns an animation that fades from an element's current color, to the defined one using [8-bit RGB hex literal][hex] to define the color                                                         |
| [`colorTo(Color color)`][colorTo(Color)]               | Returns an animation that fades from an element's current color, to the defined one using a [Color][color] to define the color.                                                                    |
| [`rotateHue(float shift)`]                             | Rotates an object's hue, as seen [here](https://tenor.com/view/vibing-rainbow-frog-gif-21005021).                                                                                                  |
| [`rotateTo(int degrees)`][rotateTo(int)]               | Rotates an object to `degrees` degrees. So, `rotateTo(360)` would do a 360° counter-clockwise flip if the object was originally at 0° rotation.                                                    |
| [`rotate(int degrees)`]                                | Rotates an object from its current rotation, to it's current rotation + `degrees`. Positive is counter-clockwise, negative is clockwise.                                                           |
| [`moveTo(int x, int y)`][moveTo(int, int)]             | Moves an object from its current position, to this specific x and y position. This is *absolute* movement, so if an element is at `100, 100` and you call `moveTo(0, 100)` it moves to `0, 100`.   |
| [`move(int x, int y)`]                                 | Moves an object from its current position, to this specific x and y position. This is *relative* movement, so if an element is at `100, 100` and you call `moveTo(0, 100)` it moves to `100, 200`. |

These methods can be called on [AnimationBuilder][AnimationBuilder] or [Drawable][Drawable], and queue animations
one after another.

```java

```

## Advanced Animation

Now that system is all well and good but it does not allow you to run multiple animations at the same time.
To do this you need to learn how animation scheduling works!

To start assigning animations to a shape, you first need to call [.animate()][animate()] on it.

```java
Circle circle = new Circle(100, 100, 40); // create a new circle
circle.colorTo(Color.RED, 3);             // make it red
circle.animate()                          // animate said circle
      .add(moveTo(100, 200), 3);          // add the following animation: move to 100, 200, 
                                          //     over the next 3 seconds.
```

You may notice another method being called to define the animation. These are defined in 
the [App][App] class, and simply return the animation to use. The only reason we did this
is to make the syntax shorter, as you don't have to construct a new object every time you 
want an animation.

Notice the [`add()`][add()] method being called. There are multiple methods available that you can use 
to schedule animations. 

| Method                     | Parameters                    | Description                                                                                                                                                  |
| -------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`add()`][add()]           | `(Animation, float duration)` | Waits until all previously scheduled animations have wrapped up, then schedules `Animation` for `duration` seconds after previous animations have wrapped up |
| [`with()`][with()]         | `(Animation, float duration)` | Schedules the next animation alongside the previous animation                                                                                                |
| [`schedule()`][schedule()] | ``                            | Schedules the animation at some point in the future, [`with()`][with()]  and [`add()`][add()]  are unaffected                                                |
| [`wait()`][wait()]         | `(float delay)`               | Schedules the next animations `delay` seconds after it normally would                                                                                        |

> ![badge-info][badge-info]<br>
> Remember, even though `duration` is a float, integers
> will auto-convert into floats so you can use them instead. So
> `.wait(3)` and `.wait(3.23)` are both valid.
> ![badge-info][badge-info]<br>
> add, with, schedule, and wait all take an optional extra parameter,
> which sets the time unit. By default it's seconds, but it can
> also be set to `TimeUnit.Frames`

```java
Circle circle = new Circle(100, 100, 40);
Square square = new Square(0, 0, 50);

circle.animate()
      .add(colorTo(Color.RED), 3, TimeUnit.Seconds);

square.animate()
      // by default, we run at 30 fps
      .with(moveTo(100, 100), 90, TimeUnit.Frames)
       
```

> ![badge-warning][badge-warning]<br>
> Please remember that these methods *schedule* animations, and
> don't actually wait for the animation to finish. If you want to run some code
> after all your scheduled animations finish, remember to use [`.sleep()`][sleep()]
>
> ```java
> Circle circle = new Circle(100, 100, 40);
> circle.animate(move(0, 100), 3);
> System.out.println("I will run before the animation finishes");
> 
> circle.animate(move(100, 0), 3);
> sleep();
> System.out.println("I will run after the animation finishes");
> ```

## Graphical Explanation

Now that probably wasn't very easy to understand, but hopefully this explanation
will help:

<table><tr><td>

```java
Square square = new Square(0, 0, 40);
```

Imagine a timeline: +1 is 1 second into the future, 
+2 is 2 seconds into the future etc.
    
</td><td width=50%><img src="svg/1.svg"/></td></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4);
```

Notice the green and blue markers, `PREV` and `NEXT`. 
`NEXT` points to the end of the last animation,
and `PREV` points to the start of the last animation.

[`add()`][add()] adds the animation after the `NEXT` marker
(previously on `Now`), and then the markers adjust for the next animation.

</td><td width=50%><img src=svg/2.svg></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4)
    .add(colorTo(Color.RED), 4);
```

Now it should be obvious how you can keep chaining together [`add()`][add()]'s
into infinity and have all the animations play one after another, 
but just this does not allow you to run two animations in parallel.
For that you need [`with()`][with()].

</td><td><img src=svg/3.svg></td></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4)
    .with(colorTo(Color.RED), 5);
```
As you can see, instead of adding the next animation after the
`NEXT` marker, it adds it after the `PREV` marker. This makes it so
both animations play at the same time.

Also note that the `NEXT` marker moved 
to accomodate the duration of [`with()`][with()].

</td><td><img src=svg/4.svg></td></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4)
    .with(colorTo(Color.RED), 5)
    .wait(1);
```

Now here, the [`wait()`][wait()] method is at play.
As you can see, [`wait()`][wait()] simply pushes back the next animation(s)
`duration` seconds. 

</td><td><img src=svg/5.svg></td></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4)
    .with(colorTo(Color.RED), 5)
    .wait(1)
    .with(rotateTo(360), 3);
```

Now if you have followed along so far this should make sense. Notice
how [`wait()`][wait()] does not cause the `NEXT` marker to go backwards;
[`wait()`][wait()] and [`add()`][add()] can only cause the markers
to go forwards.

</td><td><img src=svg/6.svg></td></tr><tr><td>

```java
Square square = new Square(0, 0, 40);

square.animate()
    .add(moveTo(100, 0), 4)
    .with(colorTo(Color.RED), 5)
    .wait(1)
    .with(rotateTo(360), 3)
    .add(colorTo(Color.BLUE), 4);
```

Again, if you have followed along so far this should make sense.
Now this is getting a bit complicated is there a more flexible
way to assign animations? Yes there is! If you remember
[`schedule()`][schedule()], let's try and rewrite it all with
that instead.

```java
Square square = new Square(0, 0, 40);

square.animate()
    .schedule(0, moveTo(100, 0), 4)
    .schedule(0, colorTo(Color.RED), 5)
    .schedule(1, rotateTo(360), 3)
    .schedule(6, colorTo(Color.BLUE), 4);
```

> ![badge-warning][badge-warning]<br>
> Remember: [`schedule()`][schedule()] does NOT move the
> `PREV` and `NEXT` markers, so it doesn't affect the
> outcome of [`wait()`][wait()] or [`add()`][add()].

</td><td><img src=svg/7.svg></td></tr>
</table>

And that's basically all there is to know about animations!

<!-- LINKS -->

[App]:                  https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html
[AnimationBuilder]:     https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html
[Drawable]:             https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/drawable/Drawable.html
[badge-warning]:        https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/warning.svg "Warning"
[badge-info]:           https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/info.svg "Info"
[animate()]:            https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.SimpleElement.html#animate()
[add()]:                https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#add(paintingcanvas.painter.animation.Animation,float,paintingcanvas.painter.misc.TimeUnit)
[schedule()]:           https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#schedule(float,paintingcanvas.painter.Event.EventRunner,paintingcanvas.painter.misc.TimeUnit,boolean)
[wait()]:               https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#wait(float,paintingcanvas.painter.misc.TimeUnit)
[_wait()]:              https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#wait()
[with()]:               https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#with(paintingcanvas.painter.animation.Animation,float,paintingcanvas.painter.misc.TimeUnit)
[colorTo(int,int,int)]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#colorTo(int,int,int)
[colorTo(Color)]:       https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#colorTo(java.awt.Color)
[colorTo(int)]:         https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#colorTo(int)
[moveTo(int, int)]:     https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#moveTo(int,int)
[rotateTo(int)]:        https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#rotateTo(int)
[sleep()]:              https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.html#sleep()

[color]: https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html
[rgb]: https://en.wikipedia.org/wiki/RGB_color_model
[hex]: https://en.wikipedia.org/wiki/RGB_color_model#Numeric_representations