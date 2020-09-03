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
The drawer can be initialized with `Drawer.create`, however this is usually not necessary as an instance of Drawer is passed to every [[Scene|Scenes and Processes]] and can be used by overriding the `render(draw: Drawer)` method.
### "Hello, Mechanica" using the Drawer
```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val draw = Drawer.create()

    Game.run {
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

Game.run {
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
Game.run {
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

### Images

### Circles/Ellipses

### Polygons

### Models

## Properties that can be set using the Drawer:
### Color

### Rotation

### Transformation

### UI and World Cameras

### Origin

## Using the Drawer with Extension Functions
