
# Animations

Now that you've got some graphics on the screen, you might want to make it a bit more dynamic. Lucky for you, 
there's a built in animation system that's simple™, easy™, and capable™.

To start assigning animations to an object, you first need to call [.animate()][animate()] on it.

```java
Circle circle = new Circle(100, 100, 40).colorTo(Color.RED);
circle.animate().moveTo(100, 200);
```

Here's a quick overview of the relevant methods:

| Method                     | Description                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [`add()`][add()]           | Schedules the animation after previous animations have wrapped up                                             |
| [`with()`][with()]         | Schedules the nexy animation with the previous animation                                                      |
| [`wait()`][wait()]         | Schedules the next animations some amount of time after it normally would                                     |
| [`schedule()`][schedule()] | Schedules the animation at some point in the future, [`with()`][with()]  and [`add()`][add()]  are unaffected |

And here are the different animations you can use:

# ** !! TODO !! **

| Method | Description |
| ------ | ----------- |
|        |             |

## Graphical Explanation

Now that probably wasn't very easy to understand, but hopefully this explanation
will help:

<div style="display:flex;flex-direction:column">
<div><div style="float:left;width:calc(50% - 2.5px)">

```java
Circle circle = new Circle(0, 0, 40);
```

Imagine a timeline: +1 is 1 second into the future, 
+2 is 2 seconds into the future etc.

</div><div style="float:right;width:calc(50% - 7.5px)">

![Example 1](https://user-images.githubusercontent.com/48413902/212576270-d9d34560-ff21-4154-96ba-732bbbae5e1b.png)

</div></div> 
<div><div style="float:left;width:calc(50% - 7.5px)">

```java
Circle circle = new Circle(0, 0, 40);

circle.animate()
    .add(moveTo(100, 0), 4);
```

Notice the two markers, `NEXT` and `PREV`. 
`NEXT` points to the end of the last animation,
and prev points to the start of the last animation.

[`add()`][add()] adds the animation after the `NEXT` marker
(previously on `NOW`), and then the markers adjust for the next animation.

</div><div style="float:right;width:calc(50% - 7.5px)">

![Example 2](https://user-images.githubusercontent.com/48413902/212576649-5ea4b5cd-a016-4628-8ee9-cae12c510c9b.png)

</div></div>
<div><div style="float:left;width:calc(50% - 7.5px)">

```java
Circle circle = new Circle(0, 0, 40);

circle.animate()
    .add(moveTo(100, 0), 4)
    .add(colorTo(Color.RED), 4);
```

Now it should be obvious how you can keep chaining together [`add()`][add()]'s
into infinity and have all the animations play one after another, 
but just this does not allow you to run two animations in parallel.
For that you need [`with()`][with()].


</div><div style="float:right;width:calc(50% - 7.5px)">

![Screenshot_20230115_201823](https://user-images.githubusercontent.com/48413902/212579366-703b879a-03a7-4f08-b7f5-b339e8fc1911.png)

</div></div>
<div><div style="float:left;width:calc(50% - 7.5px)">

```java
Circle circle = new Circle(0, 0, 40);

circle.animate()
    .add(moveTo(100, 0), 4)
    .with(colorTo(Color.RED), 5);
```
As you can see, instead of adding the next animation after the
`NEXT` marker, it adds it after the `PREV` marker. This makes it so
both animations play at the same time.

Also note that the `NEXT` marker moved 
to accomodate the duration of [`with()`][with()].

</div><div style="float:right;width:calc(50% - 7.5px)">

![Example 4](https://user-images.githubusercontent.com/48413902/212578832-43581faa-2522-4433-b8a3-5f0fdbfd993e.png)

</div></div>
<div><div style="float:left;width:calc(50% - 7.5px)">

ill do the rest later.

</div><div style="float:right;width:calc(50% - 7.5px)">

![Example 6]()

</div></div>
<div><div style="float:left;width:calc(50% - 7.5px)">

</div><div style="float:right;width:calc(50% - 7.5px)">

![Example 7]()

</div></div>
</div>

<!-- LINKS -->

[animate()]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.SimpleElement.html#animate()
[add()]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#add(paintingcanvas.painter.animation.Animation,float,paintingcanvas.painter.misc.TimeUnit)
[schedule()]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#schedule(float,paintingcanvas.painter.Event.EventRunner,paintingcanvas.painter.misc.TimeUnit,boolean)
[wait()]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#wait(float,paintingcanvas.painter.misc.TimeUnit)
[with()]: https://aspiringlich.github.io/PaintingCanvas/paintingcanvas/painter/App.AnimationBuilder.html#with(paintingcanvas.painter.animation.Animation,float,paintingcanvas.painter.misc.TimeUnit)
