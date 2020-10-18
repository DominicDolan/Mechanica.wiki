# Custom Shaders

Mechanica allows the ability to write shaders in the GLSL shader language and all of the 'shader plumbing' can take place in the background automatically. 

To understand this section fully, some prerequisite knowledge on shaders would be very helpful. If you have never looked at GLSL shaders before, some of this section might be a little hard to follow.

## Basic usage

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val vertexShader = object : ShaderScript() {
        val position = attribute(0).vec2()

        //language=GLSL
        override val main: String = """
            void main(void) {
                gl_Position = vec4($position, 0.0, 1.0);
            }
        """

    }

    val fragmentShader = object : ShaderScript() {
        val colorInput = uniform.vec4(Color.red)

        //language=GLSL
        override val main: String = """
            out vec4 colorOutput;
            
            void main(void) {
                colorOutput = $colorInput;
            }
        """

    }

    val shader = Shader.create(vertexShader, fragmentShader)
    val squareModel = Model.createUnitSquare()

    Game.loop {
        shader.render(squareModel)
    }
}
```

With reference to the above, a custom shader can be created in 4 steps:

1. Create both a vertex shader script and a fragment shader script by creating implementations of `ShaderScript`
2. Create a new instance of the shader class and pass the vertex script and the fragment script in as parameters
3. Create a model with the desired shape and attributes (see [Creating custom models](#creating-custom-models) below)
4. Render the shader in the game loop using the model that was created.

After running the code a red rectangle should appear on the screen. This red rectangle won't actually be a square despite how we used `Model.createUnitSquare()` and it also won't have a side length of 1. This is because this is a very basic shader so it is not using any of the game's viewport or matrix settings and will instead use OpenGL's default settings, this being a viewport going from -1.0 to 1.0 on both axes.

> **Note:** The comment above the main part of the shader scripts: `//language=GLSL`. This is a way of telling IntelliJ that the following string is actually code, its language being GLSL. To make this work properly the GLSL language plugin needs to be [installed into IntelliJ](https://www.jetbrains.com/help/idea/managing-plugins.html). After doing this you will get appropriate GLSL coloring and some minor IDE assistance.

The value `colorInput` inside the fragment script is a `uniform` value. Here, uniform just refers to how at a given time it's the same value for every pixel that is being rendered in the shader, however, this value can still be changed from frame to frame. We can do that by adding the following to our game loop:
```kotlin
Game.loop {
    fragmentShader.colorInput.set(Mouse.normalized.x, Mouse.normalized.y, 0.5, 1.0)
    shader.render(otherModel)
}
```
With this, the color of our "square" will change based on the mouse position.

## Creating custom models

Models with custom coordinates can be created using a number of steps. Models take a number of `Bindable`s in their constructor. These `Bindable`s could be anything that needs to be bound to the OpenGL context before drawing. You can effectively think of a model as an array of objects that can be bound for a draw call. Something like an `Image` is a bindable object, so passing an image into the model's constructor means that that image will be bound before the model is drawn and, thus, it will be possible to access that image as a texture in the shaders. Similarly, shader attributes can also be bound. These attributes work similarly to uniforms as described above, they are similar in that they act as input values for the shader, however, they are different in that their value changes for each vertex in the model.

There are a lot of moving parts to these attributes, so a lot of things need to be defined in order to create one. The `Model` class has a field called `vertexCount`, this field effectively tells OpenGL how many times the vertex shader should run for this model. Any attributes should be an array of values with an equal size to this `vertexCount` value. This means that each value of the attribute array can be passed into each iteration of the vertex shader. For example, you might want to create a triangle, this means that `vertexCount` should be set to 3 and you should pass in a 3 value array of vectors as an attribute. Then each of these vectors can be used to define the vertex locations for example. The code for this would be as follows:

**Vertex Shader:**

```kotlin
val vertexShader = object : ShaderScript() {
    // This position value is being defined as a vec2 attribute at location 0 
    val position = attribute(0).vec2()

    //language=GLSL
    override val main: String = """
        void main(void) {
            gl_Position = vec4($position, 0.0, 1.0);
        }
    """
}
```

**Defining the Model:**

```kotlin
// Define the coordinates of the triangle
val triangleCoordinates = arrayOf(
    vec(-0.25, 0.0),
    vec(0.0, 0.5),
    vec(0.25, 0.0)
)

// Use these coordinates to create a bindable attribute array
val attribute = AttributeArray
        .createFrom(vertexShader.position) // Associate this attribute array with the position value inside the vertex shader
        .createArray(triangleCoordinates) // create the attribute array using the triangleCoordinates defined above

// create a model using this attribute
val model = Model(attribute)

// Define the number of vertices. 
// This part is actually optional because the model can guess that you want 3 vertices because the array that we passed in has a size of 3
model.vertexCount = 3
```

The fragment shader script and the shader itself need to be defined as described earlier, once that is done, the following can be called inside the game loop:

```kotlin
shader.render(model)
```

If you run this, you should see a red triangle appear on the screen (assuming you didn't change the fragment shader). The shader runs according to the shader scripts we defined with attribute inputs from the model we defined.

Sometimes it might be inconvenient to access the attribute definition inside the shader script (using `vertexShader.position`) and sometimes using one model for various different shaders might be desired. For this reason, it is possible to define the attribute definition independent of any shaders. This can be done as follows:

```kotlin
val attributeDefinition = Attribute.location(0).vec2()
```

Note its similarity to declaring the attribute inside the shader script:

```kotlin
val vertexShader = object : ShaderScript() {
    val position = attribute(0).vec2()
    ...
}
```

Once the attribute definition is declared in either of these ways then the AttributeArray can be created the usual way

```kotlin
val positionAttribute = AttributeArray
            .createFrom(attributeDefinition)
            .createArray(squareCoordinates)
```

## Drawing an Image using Models and Shaders

Drawing an image requires a model with 3 bindables:

1. The position attribute as usual
2. The texture coordinate attribute
3. The image itself

The fragment shader needs to know the texture coordinates and the information about the image itself. Since the texture coordinates are getting passed into the vertex shader only, the vertex shader has to take these texture coordinates and pass them on to the fragment shader. Using this information, the shader scripts should now look like this:

```kotlin
fun main() {
    Game.configure { }

    val vertexShader = object : ShaderScript() {
        val position = attribute(0).vec2()
        val textureCoordinates = attribute(1).vec2()

        //language=GLSL
        override val main: String = """
            layout (binding=0) uniform sampler2D image;
            out vec2 tc;

            void main(void) {
                // Pass the texture coordinates through to the fragment shader
                tc = $textureCoordinates;
                gl_Position = vec4($position, 0.0, 1.0);
            }
        """

    }

    val fragmentShader = object : ShaderScript() {
        //language=GLSL
        override val main: String = """
            // This represents the image that will be bound during the draw call
            layout (binding=0) uniform sampler2D image;
            
            out vec4 colorOutput;
            in vec2 tc;
            
            void main(void) {
                colorOutput = texture(image, tc);
            }
        """
    }

    val shader = Shader.create(vertexShader, fragmentShader)
    ...
```

After this the two attributes and the image need to be defined, this is then everything that is needed for the model

```kotlin
...
fun createRectangleCoordinatesArray(left: Double, right: Double, top: Double, bottom: Double): Array<Vector> {
    return arrayOf(
            vec(left, top),
            vec(left, bottom),
            vec(right, bottom),
            vec(left, top),
            vec(right, bottom),
            vec(right, top)
    )
}

val squareCoordinates = createRectangleCoordinatesArray(-0.5, 0.5, 0.5, -0.5)

val textureCoordinates = createRectangleCoordinatesArray(0.0, 1.0, 0.0, 1.0)

val positionAttribute = AttributeArray
        .createFrom(vertexShader.position)
        .createArray(squareCoordinates)

val textureCoordinatesAttribute = AttributeArray
        .createFrom(vertexShader.textureCoordinates)
        .createArray(textureCoordinates)

val image = Image.loadImage(Res.image("testImage"))

val model = Model(positionAttribute, textureCoordinatesAttribute, image)
...
```

Now we have defined everything that is needed to draw an image to the screen. 

> **Note:** Drawing a rectangle requires 6 vertices, this is because a rectangle is made up of 2 triangles. It would be possible to create a square by defining just 4 vertices by using an `IndexArray` which is also a `Bindable` object. Also note that the top and bottom parameters that are used for the texture coordinates are upside down compared to the position coordinates (the top has a value of 0.0 and the bottom has a value of 1.0) this is because the `texture(image, tc)` function inside GLSL uses a reversed y-axis, this reversed y-axis is very common in graphics related settings.

## Using the Drawer Shader

The drawer shader is simply an extension of the ordinary shader except that it is designed specifically for use with the `Drawer` and it is the shader that all drawer calls use in the background. Implementing a `DrawerShader` instead of just a `Shader` offers a few handy features and avoids some common boiler plate code. Creating a `DrawerShader` is very similar to creating an ordinary shader. Simply use `DrawerScript`s for the scripts. This is the very first example but with `DrawerShader`:

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
    }

    val vertexShader = object : DrawerScript() {
        //language=GLSL
        override val main: String = """
            void main(void) {
                gl_Position = vec4($position, 1.0);
            }
        """

    }

    val fragmentShader = object : DrawerScript() {
        //language=GLSL
        override val main: String = """
            out vec4 colorOutput;
            
            void main(void) {
                colorOutput = $color;
            }
        """

    }

    val shader = DrawerShader.create(vertexShader, fragmentShader)

    val draw = Drawer.create()
    
    Game.loop {
        val colorFromMouse = Color.rgba(Mouse.normalized.x, Mouse.normalized.y, 0.5, 1.0)
        draw.color(colorFromMouse).shader(shader)
    }
}
```

There are a few things to note here. First, neither the position nor the color need to be declared inside the shader scripts, they can just be used as if they were already declared (note that this `position` attribute is a vec3 not a vec2). Second of all, no model was ever created, this is because the `Drawer` class has a default model already (which is a unit square). Third, the color could be set using the drawer function with `draw.color(colorFromMouse)` and this automatically assigned that color to the shader, however, it would be just as valid to assign it the same way as before with `fragmentShader.color.set(colorFromMouse)`.

So far all of these "square" models have not made anything square and have instead produced rectangles. It would also be helpful to be able to move these models around or rotate them without redefining their position attributes. To do both of these things we will use matrices. The `DrawerShader` already has the relevent matrices built into the `DrawerScripts` so doing this is a simple matter. Simply use the above code but change the vertexShader to this:

```kotlin
val vertexShader = object : DrawerScript() {
    //language=GLSL
    override val main: String = """
        void main(void) {
            gl_Position = projection*view*transformation*vec4($position, 1.0);
        }
    """
}
```

After running this, a perfectly square shape should show up on screen, this is because of the projection matrix that the position was multiplied by. The height of the square should be a tenth of the window height. This is because the game was configured to have viewport height of 10.0 and the default size for the model is 1.0 by 1.0. Because the position was also multiplied by the transformation matrix, we can now change the size and position of the square using the same drawer functions that are used for every other shape:

```kotlin
// Pass the color red into the shader and scale it by 3.0x0.5 and move it to (-4, 3)
draw.red.transformed.scale(3.0, 0.5).translate(-4.0, 3.0).shader(shader)
```

Because the model started out as 1x1, scaling it by 3.0 and 0.5 will give it a with of 3.0 units and a height 0.5. Rotating and skewing and other such transformations should also work. Multiplying the position by the view matrix means that this shape will move appropriately when the camera moves or zooms in or out. Instead of multiplying by each of the matrices every time, there is a function built in to do that for us:

```kotlin
val vertexShader = object : DrawerScript() {
    //language=GLSL
    override val main: String = """
        void main(void) {
            gl_Position = matrices(vec4($position, 1.0));
        }
    """
}
```

This will do the same thing as before with the addition that it will choose the right view matrix based on whether the drawer specified the ui camera or the world camera.

