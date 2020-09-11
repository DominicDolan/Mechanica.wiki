# Scenes and Processes

Scenes and Processes are a feature of Mechanica that will allow you to organize your game code and your game loop neatly and efficiently. The idea is to have one main scene which changes when the entire scene changes. For example, when exiting the from the game to the main menu, the main scene would go from maybe a level scene to a main menu scene.

Within these main scenes there can then be sub scenes and more sub scenes can be within them to create scenes within scenes within scenes. The player's sprite could be its own scene, the enemies could have there own scene or the physics could have its own process to work in

## Scenes vs Processes vs Updateables

A Scene is a class which can both update and render whatever is desired, it can also use `addScene(Scene)` to add more child scenes. Similarly it can call `addProcess(Process)` to add a child process. Processes can only update the state of the game, they do not have a render method. Processes can also call `addProcess(Process)` to add child processes but they have no `addScene(Scene)` method. Updateables can be added as a child using `addProcess(Updateable)` to either a scene or a process. Like processes, updateables only have an update method, however updateables are far simpler and can't have any children. They are for simpler things like updating an animation's progress or managing a timer.

`Updateable` is an interface, it contains a single method with the signature `fun update(delta: Double)`, `Process` implements `Updateable` and adds a lot more functionality. `Scene` in turn extends `Process` and adds even more methods, most notably of which is the render method.

## Setting up the Starting Scene

The very first scene can be set while configuring the game. This can be shown with a very basic example:

```kotlin
import com.mechanica.engine.config.configure
import com.mechanica.engine.drawer.Drawer
import com.mechanica.engine.game.Game
import com.mechanica.engine.scenes.scenes.Scene
import com.mechanica.engine.unit.angle.degrees

fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { SceneDemo() }
    }

    Game.run()
}

class SceneDemo : Scene() {

    var angle = 0.0

    override fun update(delta: Double) {
        // Update the angle by 30 degrees every second
        angle += delta*30.0
    }

    override fun render(draw: Drawer) {
        // Draw a rectangle at the specified angle
        draw.centered.red.rotated(angle.degrees).rectangle()
    }
}
```

As shown above `setStartingScene { }` was called inside the configure block. Running the above code should show a red square slowly rotating on the screen.

Because the `ScreenDemo` class above is a main scene, it is probably better to make it extend `WorldScene`, this is simply a convenience class which ensures that the `camera` property of the class refers to the world camera as opposed to the UI camera (which you would get if you extended `UIScene` instead). 

To change from one scene to another, scenes have an extension function, namely `setNewMainScene { Scene }`.

Let's make it so that we change to a different scene when the space bar is pressed:

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { SceneDemo1() }
    }

    Game.run()
}

// Implementing 'Inputs' like this gives access to instances of 'Keyboard' and 'Mouse'
class SceneDemo1 : WorldScene(), Inputs by Inputs.create() {

    var angle = 0.0

    override fun update(delta: Double) {
        angle += delta*30.0
        if (keyboard.space.hasBeenPressed) {
            setNewMainScene { SceneDemo2() }
        }
    }

    override fun render(draw: Drawer) {
        draw.centered.red.rotated(angle.degrees).rectangle()
    }
}

class SceneDemo2 : WorldScene(), Inputs by Inputs.create() {

    var xPosition = 0.0

    override fun update(delta: Double) {
        xPosition += delta*3.0
        xPosition %= (camera.width/2.0)
        if (keyboard.space.hasBeenPressed) {
            setNewMainScene { SceneDemo1() }
        }
    }

    override fun render(draw: Drawer) {
        draw.radius(0.5).green.rectangle(x = xPosition, width = 2.0)
    }
}
```

When running the above code, pressing space bar will toggle between the two scenes

## Adding Child Scenes

Child scenes can be added to every scene using `addScene(Scene)`. Note that this function returns the scene that was created. As an example we could create a 'Player' scene, which will represent the player sprite. In our case the player will simply be a blue square

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { PlayScene() }
    }

    Game.run()
}

class PlayScene : WorldScene() {
    val player = addScene(Player())
}

class Player : MovingSprite(), Inputs by Inputs.create() {
    private val speed = 2.0

    override fun update(delta: Double) {
        if (keyboard.up()) {
            position.y += delta*speed
        }
        if (keyboard.down()) {
            position.y -= delta*speed
        }
        if (keyboard.left()) {
            position.x -= delta*speed
        }
        if (keyboard.right()) {
            position.x += delta*speed
        }
    }

    override fun render(draw: Drawer) {
        draw.inView.blue.rectangle()
    }
}
```

In this case we set the main scene to be `PlayScene`, the only thing that this scene does is to add a `Player` scene. `Player` extends from `MovingSprite`, this is a built in class that makes working with sprites easier. The `MovingSprite` class contains a `View` object which can be defined to the location and dimensions desired (the default is a unit square at the origin). `MovingSprite` contains a `position` variable which can be changed to move the view around. In this case, the positions are changed based on the keyboard inputs.

> **Note:** `MovingSprite` allows the value of `position` to be changed. There is also `StaticSprite` which does not allow movement and `DynamicSprite` which allows movement as well as allowing the width and the height to change

Inside render, `draw.inView` is called, this is a convenience method for drawing something according to the location and dimensions of the `view` object
