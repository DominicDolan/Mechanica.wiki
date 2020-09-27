# Input

Input values can be obtained using the `Keyboard` and `Mouse` classes. A custom class of `Key`s can be created for custom controls. Controller input and other types such as touch input is not yet supported.

## Basic Usage
```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val draw = Drawer.create()

    val keyboard = Keyboard.create()
    val mouse = Mouse.create()

    var hue = 0.degrees

    Game.loop {
        // Change the hue when the space bar is pressed
        if (keyboard.space.hasBeenPressed) {
            hue += 30.degrees
        }

        // Draw a circle at the position of the mouse cursor
        draw.centered.red.hue(hue).circle(mouse.world)
    }
}
```

> **Note:** Instead of creating new instances using `Keyboard.create()` and `Mouse.create()`, it is possible to call the same methods using the companion objects (Example: `Keyboard.space.hasBeenPressed` can be called with the same effect). Because this is using a global instance, it is recommended to only do this for debugging purposes. There is a quirk to how the `.hasBeenPressed` is programmed in that if it is called for the same key twice in one game loop, the second call will never return true.

## Keyboard Input

Almost all the main keys are available inside the `Keyboard` class. Within each key there are 3 booleans that can be accessed: `.isDown` which returns true when the key is pressed `.hasBeenDown` which returns true **once** after the key is first pressed and `.hasBeenReleased` which returns true **once** after the key is released. For convenience, `.invoke()` can also be called which does the exact same thing as `.isDown`. This is an [operator overload](https://kotlinlang.org/docs/reference/operator-overloading.html) so just the parentheses can be used: `keyboard.space()` will return true if the space key is currently being pressed

To create a circle that moves with WASD, the following can be done inside a scene:

```kotlin
class DPadExample : Scene(), Inputs by Inputs.create() {
    private var position = DynamicVector.create(0.0, 0.0)
    private val speed = 2.0

    override fun update(delta: Double) {
        if (keyboard.W()) {
            // Move up
            position.y += speed*delta
        }
        if (keyboard.S()) {
            // Move down
            position.y -= speed*delta
        }
        if (keyboard.D()) {
            // Move left
            position.y += speed*delta
        }
        if (keyboard.A()) {
            // Move right
            position.y -= speed*delta
        }
    }

    override fun render(draw: Drawer) {
        // Draw a red circle at the specified position
        draw.centered.red.circle(position)
    }
}
```

In video games it is common to want to move up, down, left and right so for this reason there is a built in `DPad` object to make input like this easier. A `DPad` object can be created by passing in the required keys for down, up, left and right: `val dPad = DPad(keyboard.S, keyboard.W, keyboard.A, keyboard.D)`. This dPad variable has a `value` vector inside it which will have a value depending on what keys are pressed, a value of `(1.0, 0.0)` would mean that W is being pressed for example.

The previous code could, instead, be replaced with this:

```kotlin
class DPadExample : Scene(), Inputs by Inputs.create() {
    private var position = DynamicVector.create(0.0, 0.0)
    private val speed = 2.0
    
    // The speed is being passed in as a multiplier, this means that if W is pressed the value will return (2.0, 0.0)
    private val dPad = DPad(keyboard.S, keyboard.W, keyboard.A, keyboard.D, multiplier = speed)

    override fun update(delta: Double) {
        // Multiply the value by delta to make it framerate independent and add it to position
        position += vec(dPad.value)*delta
    }

    override fun render(draw: Drawer) {
        // Draw a red circle at the specified position
        draw.centered.red.circle(position)
    }
}
```

Instead of using the keys from the `keyboard` property, it is equally valid to create new instances of the keys: `DPad(Key(KeyIDs.S), Key(KeyIDs.W), Key(KeyIDs.A), Key(KeyIDs.D), speed)`. Additionally, to make this even tidier, there is also a built in convenience function for creating this exact DPad object: `val dPad = DPad.createWithWASD(speed)`

> **Note:** the above line `position += vec(dPad.value)*delta`. This line is doing vector maths and it is being done through [operator overloading](https://kotlinlang.org/docs/reference/operator-overloading.html). `position` is a vector object and so is `dPad.value`. It is recommended to do vector maths using `LightweightVector`s instead of ordinary vectors, the function `vec()` is a way of casting from an ordinary vector to a `LightweightVector`. See [[Use of Inline Classes]] for more info on this.

## Mouse Input

The mouse class takes care of the mouse buttons in the same way as that the keyboard class takes care of Keys, however, the mouse class has additional functionality for taking care of the cursor position and for scroll input.

For tracking the cursor, the mouse class has
* `mouse.world` for tracking where the mouse is in the `WorldCamera`
* `mouse.ui` for tracking where the mouse is in the `UICamera`
* `mouse.pixel` for tracking the cursor in pixel values in the window
* `mouse.normalized` where the values always land between 0.0 and 1.0. The bottom left of the screen has a value of (0.0, 0.0) and the top right has a value of (1.0, 1.0)

The scroll values in the mouse behave the same as the `Key` values in the keyboard with the exception that they contain a `distance` value which represents the distance scrolled. It is positive for scrolling down and negative for scrolling up

All of this behavior is represented in the following example. This program will put a spot on the screen when the mouse is clicked and it can be scrolled up and scrolled down

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { MouseExample() }
    }

    Game.loop()
}

// Make sure to extend WorldScene instead of just scene or UIScene, in this way the camera property can be changed
class MouseExample : WorldScene(), Inputs by Inputs.create() {
    private var circlePositions = ArrayList<Vector>()

    override fun update(delta: Double) {
        // When Mouse Button 1 is clicked (the left click) add a new circle to draw
        if (mouse.MB1.hasBeenPressed) {
            circlePositions.add(vec(mouse.world))
        }

    }

    override fun render(draw: Drawer) {

        for (position in circlePositions) {
            draw.red.circle(position, 0.5)
        }

        // Draw a semi transparent circle where the mouse cursor is
        draw.red.alpha(0.5).circle(mouse.world, 0.5)

        // Change the camera Y position based on the scroll. It's generally better to change anything about the camera at the end of the render phase
        if (mouse.scroll.hasBeenPressed) {
            camera.y += mouse.scroll.distance
        }
    }
}
```

## Custom Controls

It is advisable to use a custom controls class to control your game rather than directly controlling it with the `Mouse` and `Keyboard` objects. This means that instead of making your character jump with `Keyboard.space`, it is better to make your character jump with `MyControls.jump`. Achieving this is very simple, just create a class and instantiate our own set of keys:

```kotlin
class MyControls {
    val jump = Key(KeyIDs.SPACE)

    val select = Key(KeyIDs.M1, KeyIDs.ENTER)

    val left = Key(KeyIDs.A, KeyIDs.LEFT)
    val right = Key(KeyIDs.D, KeyIDs.RIGHT)

    val back = Key(KeyIDs.ESC, KeyIDs.BACKSPACE)
}
```

Note that two values can be passed in for something like back. This means that `back` will be considered pressed if ESC or backspace are pressed. It's also possible to have two controls that refer to the same key. As an example `val fire = Key(KeyIDs.M1)` could be added even though `KeyIDs.M1` is already used in the `select` control.

Using a custom controls class makes it much easier to change the controls of your game around or even to make an in game settings screen for changing key bindings.