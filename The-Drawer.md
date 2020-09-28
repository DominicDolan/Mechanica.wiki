The Drawer allows you to draw anything from a rounded rectangle to a 3D model in a very readable way

**Basic usage:**
```kotlin
// During initializaton:
val draw = Drawer.create()

// In the game loop
draw.centered.red.rotated(30.degrees).rectangle(0.0, 0.0, 2.0, 3.0)
```
The above This will draw a red rectangle that is centered at the location (0.0, 0.0) with
a width of 2.0 and a height of 3.0 and it will be rotated counter-clockwise by 30 degrees 

# Using the Drawer to draw almost anything
## Initialization
The drawer can be initialized with `Drawer.create()`, however this is usually not necessary as an instance of Drawer is passed to every [[Scene|Scenes and Processes]] through the `render(draw: Drawer)` method and can be used by overriding it.

### "Hello, Mechanica" using the Drawer
```kotlin
import com.mechanica.engine.config.configure
import com.mechanica.engine.drawer.Drawer
import com.mechanica.engine.game.Game

fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val draw = Drawer.create()

    Game.loop {
        draw.centered.grey.text("Hello, Mechanica")
    }
}
```
This should show "Hello, Mechanica" in the center of the screen. The text should be quite large because we set the viewport height to be 10.0 units and the default line height for text is 1.0 unit, meaning the height of the text will be aproximately a tenth of the window height.

## Objects that can be drawn using the Drawer:
### Text
Text can be drawn as seen above. The text method has to take either a string or a text object as a parameter and the other position and size parameters are optional. It is more efficient to pass in a text object rather than a string as it is more efficient and allows a custom font. this can be seen below
```kotlin
val draw = Drawer.create()

// This will work if there is a ttf file called "Some-Font.ttf" in "resources/res/fonts"
val font = Font.create(Res.font("Some-Font"))

// Pass the font into a text object
val text = Text("Hello, Mechanica", font)

Game.loop {
    // Draw the text object instead of a string, this time the size is set to be 0.5 as well. The size is equal to the vertical height of a line
    draw.centered.grey.text(text, size = 0.5)
}
```
> **Note:** New line characters can also be passed as text and it will render the appropriate characters on a new line
There are other advantages to using a text object such as being able to get the width of some text. This might be useful for
drawing a square around a bit of text.

```kotlin
val text = Text("Mechanica")
val draw = Drawer.create()
Game.loop {
    val padding = 0.1
    val textSize = 0.5

    // calling 'getEndOfLinePosition(0)' will get the position of the end of the first line of text, ie. the length of that line of text
    // It is multiplied by the text size to scale the length to what will be seen on screen
    val width = textSize*text.getEndOfLinePosition(0)

    // Here the 'radius' setting is being used to create a rounded rectangle.
    // Note the use of 'ui' as well. 'ui' is called by default on text, but needs to be called explicitly on a rectangle
    draw.ui.radius(padding).centered.blue.rectangle(0.0, 0.0, width + 2*padding, textSize + 2*padding)

    draw.centered.grey.text(text, size = textSize)
}
```
Running the above should show the word "Mechanica" with a blue box behind it.
The text might not look centered vertically because line spacing is placed above a line rather than below it.

### Rectangles
We have also seen rectangles used in the code above. Using rectangles is arguably simpler than text. A rectangle can be drawn as you would expect:
```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val draw = Drawer.create()

    Game.loop {
        draw.green.rectangle(-2.0, -3.0, 4.0, 6.0)
    }
}
```
This will draw a green rectangle at the position (-2.0, -3.0) with a width of 4.0, and a height of 6.0. Note that this time we did not use
'centered' this means that the position (-2.0, -3.0) defines where the bottom left of the rectangle will be rather than the center.

Rectangles are affected by the 'radius' property to give the rectangles rounded corners:
```kotlin
Game.loop {
    // The corners of the rectangle will now have a radius of 0.5
    draw.green.radius(0.5).rectangle(-2.0, -3.0, 4.0, 6.0)
}
```
### Images
Images work in a very similar way to rectangles, the only difference is that they take an Image parameter:
```kotlin
// This will work as long as there is an image called "some-image.png" in the "resources/res/images" folder
val image = Image.loadImage(Res.image("some-image"))

Game.loop {
    draw.image(image, 1.0, 0.0, 2.0, 2.0)
}
```
This will draw an image at coordinates (1.0, 0.0) with a width and height of 2.0

### Circles/Ellipses
An ellipse/oval takes the same parameters as a rectangle and instead draws an ellipse with the specified width and height, and it is affected by much of the same properties such as 'centered'

A circle on the other hand takes position values and a radius value. Instead of specifying the radius, the 'radius property can be defined instead'
```kotlin
// position: (0.0, 0.0), radius: 0.5
draw.circle(0.0, 0.0, 0.5)

// OR
draw.radius(0.5).circle(0.0, 0.0)
```
Note that a circle is already 'centered' by default

### Polygons
Polygons can be drawn using a PolygonModel. Passing in a set of points to the constructor of Polygon model will triangulate the points (using a Graham Scan Algorithm) for displaying to the screen. This triangulation only supports simple polygons, meaning that a polygon with holes or complex intersecting geometry will not work as expected. To define a polygon model:
```kotlin
val points = arrayOf(
        Vector.create(0.0, 0.0),
        Vector.create(0.5, 0.1),
        Vector.create(1.0, 0.0),
        Vector.create(0.5, 0.5),
        Vector.create(1.0, 0.7),
        Vector.create(1.0, 1.0),
        Vector.create(0.7, 1.0),
        Vector.create(0.7, 0.65),
        Vector.create(0.0, 1.0),
        Vector.create(0.2, 0.5),
        Vector.create(0.0, 0.0)
)

val polygonModel = PolygonModel(points)
```
`Vector` is part of the game engine and refers to a 2D vector with just an x and y coordinate. Here an array of them is used to define the outline of a polygon and then passed into PolygonModel.

> **Note:** Instead of using `Vector.create(Double, Double)`, you can also use the static function `vec(Double, Double)`, this function has one advantage in that it returns an `InlineVector`. This is very efficient and can be used inside the game loop. See [[Use of Inline Classes]] for more info.

Now drawing the polygon is easy:
```kotlin
draw.red.polygon(polygonModel)
```
To scale or translate the polygon, do the following
```kotlin
draw.transformed.scale(3, 3).translate(4, -2).red.polygon(polygonModel)
```
This notation using 'transformed' is described further in the [transformation section](#Transformation) below

### Models
Everything is drawn with a model. A model holds information about the coordinates and other attributes that are needed to draw the shape. So far, we have drawn text, which uses a `TextModel` in the background, and a polygon where we used a `PolygonModel`. Similarly, drawing an Image uses an `ImageModel` and then rectangles, ellipses and circles use a basic square model that is scaled and translated appropriately.

To demonstrate this we can show that using `draw.model()` instead of `draw.polygon()` in the example above will do effectively the same thing.
```kotlin
draw.red.model(polygonModel)
```
Custom models can be created relatively easily. Let's create our own model to draw a rectangle to demonstrate.

First we need to create an instance of `Model`, the constructor takes an array of `Bindable` objects. This basically refers to anything that can be bound to the OpenGL context before the draw call. These bindables could be things like the image that we want to draw or the coordinates of the vertices that are to be drawn.

To create our own square model we need just one bindable, the bindable to describe the vertices of two triangles that make a square. There is a built in way of doing this
```kotlin
val vertices = Attribute.location(0).vec2().createUnitQuad()
```
There is a lot going on here and a full explanation of what is happening can be found in the [[Custom Shaders]] documentation. But on a basic level the `Drawer` will see an attribute at location 0. The `Drawer` assumes that location 0 is for position/vertex information (location 1 is for texture coordinate information), after this we define it to be a 2D vector attribute and we can create a unit quad out of that. A unit quad simply being a square with a side length of 1.0.

We can instantiate and draw this using the `draw.model()` function:
```kotlin
val squareModel = Model(vertices)

// In the game loop
draw.grey.model(squareModel)
```

Creating our own `ImageModel` is a little more complex but can be done as follows:
```kotlin
val image = Image.loadImage(Res.image("some-image"))
val vertices = Attribute.location(0).vec2().createUnitQuad()
val texCoords = Attribute.location(1).vec2().createInvertedUnitQuad()

val imageModel = Model(image, vertices, texCoords)
```

However, if we draw this as we did the previous model, nothing interesting happens, it will still just be a blank square. That is because we need to add a parameter to the `draw.model()` function which will tell it to use the texture color instead of the color defined by the drawer.
```kotlin
draw.model(imageModel, blend = 1f)
```

the blend parameter is set to 1f (it is usually 0f) this will tell the drawer to use the texture colors instead. You can try experimenting with this by doing something like:
```kotlin
draw.red.model(imageModel, blend = 0.5f)
```

Setting the blend factor to 0.5f means that the image color and the drawer color (which is red in this case) will be blended half and half.

Again, a lot more details can be found about models, attributes, uniforms and shaders in the [[Custom Shaders]] section.
## Properties that can be set using the Drawer:
Before drawing anything with the Drawer we can set various properties such as the color and position. We have seen this already with things like:
```kotlin
draw.centered.ui.red.rectangle()
```
In this case the 'centered' refers to the origin, 'ui' refers to the camera to use and 'red' refers to the color.These and other properties can be set for every draw call

### Color

As we have seen color can be set using the actual color names like 'red', 'green' or 'yellow'. However it is also possible to set custom colors
```kotlin
draw.color(0x964B00FF).rectangle()
```
This will create a brown rectangle.

It is equally valid to pass in a `Color` variable
```kotlin
val brown = Color.rgba(0.6, 0.3, 0.0, 1.0)

draw.color(brown).rectangle()
```

After any color call, the color can then be edited further using more commands. For example, a dark red color can be obtained with `draw.red.lightness(0.2).rectangle()`
```kotlin

// light blue
draw.blue.lightness(0.9).rectangle()

// Faded green
draw.green.saturation(0.1).rectangle(x = 1.0)

// Hue shift from brown to a (not very pleasant looking) shade of green
draw.color(0x964B00FF).hue(60.degrees).rectangle(x = 2.0)
```

> **Note** Lightness is on a scale from 0.0 to 1.0 where 0.0 is black and 1.0 is white. "Pure" colors (colors that are on the edge of a color wheel or in a rainbow) have a lightness of 0.5. Saturation is also on a scale of 0.0 to 1.0, however, "pure" colors have a saturation of 1.0. A saturation of 0.0 is usually some shade of gray. Giving a color a saturation of 0.0 is turning it into the black and white version of that color, imagine taking all the color out and just leaving the lightness.

`draw.color` implements the `Color` interface which means that it can be used as a color itself and the red, green and blue values can be returned from it
```kotlin
val currentColor: Color = draw.color
val redValue = currentColor.r
```

### Transformation

Objects drawn with the Drawer can be transformed by using the `.transformed` property

```kotlin
// Draw a rectangle translated to position (1.0, 2.0), that has been scaled by 3.0 in both the x and y directions
draw.blue.transformed(1.0, 2.0, 3.0, 3.0).rectangle()
```

The above will scale the rectangle by 3.0 and because the default rectangle has a width of 1.0 and a height of 1.0, scaling each side by 3.0 will give a width and height of 3.0

Alternatively there are properties within `.transformed` that can be used to achieve the same thing
```kotlin
draw.blue.transformed.translate(1.0, 2.0).scale(3.0).rectangle()
```

This means that there are 3 different ways of getting the desired rectangle

```kotlin
// Method 1:
draw.blue.transformed(1.0, 2.0, 3.0, 3.0).rectangle()

// Method 2:
draw.blue.transformed.translate(1.0, 2.0).scale(3.0).rectangle()

// Method 3
draw.blue.rectangle(1.0, 2.0, 3.0, 3.0)
```

We have seen method 3 being done before in the previous examples. In the background it is doing the exact same thing as the other methods.

> **Note:** What will happen if two of these methods are used in the same draw call? You might think that one will override the other but actually the transformations get added on top of each other, translations will get added to the previous translation and scaling will multiply by the previous scaling. Being designed in this way has some benefits which we will see in the [extension function section](#Using-the-Drawer-with-Extension-Functions) below.

Besides scale and translate, there is also the `.skew` operation

```kotlin
draw.blue.transformed.skew(20.degrees).rectangle()
```

A custom Matrix4f can be passed into the transformation property for much more custom behaviour, this matrix will be multiplied by the default matrix so that transformation properties can be added together.

### Rotation

Rotation is so common that it is outside of the `.transformed` property, it is intuitive to use

```kotlin
draw.blue.rotated(20.degrees).rectangle(width = 2.0)
```

The `.about()` function can be specified on a rotation. This will make the object rotate around a different point.

```kotlin
// Make the angle based off of the mouse position so that the center of rotation can be seen properly
val angle = (Mouse.normalized.y*180)
draw.blue.rotated(angle.degrees).about(1.0, 1.0).rectangle(width = 2.0)
```
When the mouse moves vertically up and down, the rectangle rotates about a point at the top middle of the rectangle. This point is at (1.0, 1.0) in the internal coordinates of the rectangle but it is (0.0, 0.0) in the world coordinates. See the [origin section](#Origin) for more details on how this works

### UI and World Cameras

There are two camera views that can be used. The world camera can be moved and changed, it allows you to zoom in and out and move to follow a character or something similar. The other is the UI camera which is static and can be used to show text on the screen and other UI elements. Each scene has a `camera` property that is either a UI camera or a world camera (see more in [[Scenes and Processes]]). Similarly, objects can be drawn using either of the cameras

```
// Draw text that will stay where it is on screen
draw.ui.blue.text("UI Text")

// Draw text that is in the world, and will move as such
draw.world.red.text("World Text", y = -1.0)
```

If you run the above code you might notice that the two lines of text are of different sizes. This is intentional and it is due to the _content scale_ of the operating system. 

> If you are running Windows, you can find the content scale by going to the desktop, right clicking and selecting **Display settings**. Under **Scale and layout** there is an option that says **Change the size of text, apps and other items** and it might be set to a value like 150%. This means the UI Camera in the game will show items to be 1.5 times bigger then world camera items. This will make it in line with how other GUI components look across the operating system.

### Origin

The origin of an object can be set using the `.origin` property. This is effectively a way of defining where an object should be drawn from. For example, the `.centered` property that we have seen already, uses the origin property, it tells the Drawer to draw the object from the center.
```kotlin
draw.centered.grey.rectangle(1.0, 1.0)
```
This code draws a rectangle at (1.0, 1.0), however, it is centered, this means that the center of the rectangle is at (0.0, 0.0). Let's write this code again but using the origin property instead

```kotlin
draw.origin.normalized(0.5, 0.5).grey.rectangle(1.0, 1.0)
```

What is happening here is that we are telling the Drawer to place the point (0.5, 0.5) within the rectangle at the point (1.0, 1.0) in the world. Another way of saying this is that the (x, y) position of the rectangle defines where the center of the rectangle is. Note that it is the `.normalized()` function that is used instead of `.relative()`, this is referring to normalized scaling of the origin. So `.normalized(0.5, 0.5)` means that we want to set the origin of the rectangle to be halfway across horizontally and halfway up vertically regardless of the size of the rectangle. `.normalized()` behaves like the rectangle always has a width and a height of 1.0.

On the other hand `.origin.relative()` does not consider the width and height of the rectangle. However, the coordinates it takes are still relative to the position of the rectangle.

```kotlin
// Default, the (x, y) value of the rectangle (which is (1.0, 1.0) in this case), is at the bottom left corner
draw.origin.relative(0.0, 0.0).grey.rectangle(1.0, 1.0)

// Centered horizontally
draw.origin.normalized(0.5, 0.0).grey.rectangle(1.0, 1.0)

// Centered horizontally but only for a rectangle of this width 
draw.origin.relative(1.5, 0.0).grey.rectangle(1.0, 1.0, 3.0, 1.0)

// Centered vertically and aligned right
draw.origin.normalized(1.0, 0.5).grey.rectangle(1.0, 1.0)

// The rectangle gets drawn 3.0 units away from the center and rotates with the mouse cursor
draw.origin.normalized(-3.0, 0.5).rotated(Mouse.world.theta).grey.rectangle()
```

> **Note:** When using a custom model or a polygon, the Drawer does not know the width or height of the model so this origin property might not have the desired effect.

## Using the Drawer with Extension Functions

Kotlin offers a feature called [Extension Functions](https://kotlinlang.org/docs/reference/extensions.html) which can be very helpful when working with the Drawer. For example, let's imagine that you are continually drawing a dialog box in a specific way, you could define an extension function to reduce code duplication.

```kotlin
fun Drawer.dialogBox(x: Double, y: Double, width: Double, height: Double) {
    this.centered.magenta.lightness(0.2).radius(0.5).rectangle(x, y, width, height)
}
```

After defining this function you can simply call it with the Drawer `draw.dialogBox(1.0, 1.0, 4.0, 2.0)` to always create a box with the same properties.

Note that it is not necessary to actually draw something, an extension function could just be used to adjust the properties of something to draw

```kotlin
val Drawer.asDialogBox: Drawer
    get() = this.centered.magenta.lightness(0.2).radius(0.5)
```

This can then be used in a similar way: `draw.asDialogBox.rectangle(1.0, 1.0, 4.0, 2.0)`, this has the advantage that something other than a rectangle could be drawn. An image or a circle could be drawn width the same properties or imagine there is just one instance in which you do not want the object to be centered, then you can undo that for just that instance:
```kotlin
draw.asDialogBox.origin.normalized(0.0, 0.0).rectangle(1.0, 1.0, 4.0, 2.0)
```

Extensions can be used to specify the general position of various objects
```kotlin
val Drawer.inSideBar: Drawer
    get() = this.ui.transformed.translate(Game.ui.left + sideBarPosition, 0.0)
```

Now everything that is drawn using `inSideBar` will be moved to the left of the screen and `sideBarPosition` can be used to move all the elements in this side bar, if, for example, you want the side bar to slide in and out.
