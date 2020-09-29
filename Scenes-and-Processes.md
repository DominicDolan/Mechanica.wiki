# Scenes and Processes

Scenes and Processes are a feature of Mechanica that will allow you to organize your game code and your game loop neatly and efficiently. The idea is to have one main scene which changes when the entire scene changes. For example, when exiting the from the game to the main menu, the main scene would go from maybe a level scene to a main menu scene.

Within these main scenes there can then be sub scenes and more sub scenes can be within them to create scenes within scenes within scenes. The player's sprite could be its own scene, the enemies could have there own scene or the physics could have its own process to work in

## Basic Usage
```kotlin
// During configuration use `setStartingScene` for the initial scene
fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { MyScene() }
    }

    Game.loop()
}

class MyScene : Scene() {
    // Child scenes can be added to this scene
    val sprite = addScene(MyMovingSprite())

    // update() and render() can be overriden here
}

// Moving sprite is a useful type of scene that allows the position of the scene to be moved
class MyMovingSprite : MovingSprite()
```

## Scene and Process Classes

This is a list of scenes and processes that are built in to the game engine and should be overriden

### Scenes

* **Scene:** A basic scene with nothing extra added to it
* **WorldScene:** A scene in which the `camera` property is the game's `WorldCamera`
* **UIScene:** A scene in which the `camera` property is the game's `UICamera`
* **LoadScene:** A scene designed for rendering something simple while doing something in the background that might take some time. This is multithreaded, so some care should be taken in regards to thread safety.
* **StaticSprite:** A scene which contains a `View` property designed  to describe this sprite's position and dimensions. Also, `draw.inView` can be called on the `Drawer` to draw something according to the `View`
* **MovingSprite:** The same as the `StaticSprite` but the position property is a `DynamicVector` and is mutable.
* **DynamicSprite:** The same as the `MovingSprite` but the width and height properties are mutable.
* **DukeUIScene** Part of the [[Mechanica UI]] module. This scene is for making more complex UI components using `DukeUI`

### Processes
* **LoadProcess:** The same as `LoadScene` but it doesn't render anything. It is simply for loading objects in a separate thread.
* **FrameAnimation:** for managing a frame by frame animation. Since this is a process, rendering the active frame needs to be called separately
* **AnimationFormula:** for animating a double value based on a defined formula, useful for UI animations.
 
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

    Game.loop()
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

    Game.loop()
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

## Creating a Simple Game with Scenes

> **Note** the full source code for this mini game can be found [here](https://github.com/DominicDolan/Mechanica/blob/develop/samples/src/main/kotlin/com/mechanica/engine/samples/scenes/MiniGame.kt), it is in a single file in the samples module of Mecahnica.

To demonstrate the power of Scenes and Processes and to show how they can allow you to more easily organize your code base, let's make a very, very simple game. This game will involve the player, being a blue square, moving around to avoid the enemies, which will be red squares. We will start by creating a very basic `PlayScene`. This will be the main scene and all the child scenes can be added to it.

### Adding Child Scenes

Child scenes can be added to every scene using `addScene(Scene)`. Note that this function returns the scene that was created. As an example we will create the 'Player' scene to represent the player sprite. In our case the player will simply be a blue square.

```kotlin
fun main() {
    Game.configure {
        setViewport(height = 10.0)
        setStartingScene { PlayScene() }
    }

    Game.loop()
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

Inside render, `draw.inView` is called, this is a convenience method for drawing something according to the location and dimensions of the `view` object.

Next, we want to create an `Enemy` scene, which will simply be rendered as a red square

```kotlin
class Enemy : MovingSprite() {
    private val startingPosition: InlineVector
    private val direction: Degree

    private val speedVector: InlineVector
    private val travelDistance = 15.0

    init {
        val randomAngle = (Math.random()*360.0).degrees

        // This will set the starting position to be a radius of 'travelDistance' away from the center at an angle of 'randomAngle'
        startingPosition = vec(travelDistance, randomAngle)
        position.set(startingPosition)

        // Set the travel direction to be approximately the opposite to the starting direction with just a bit of randomness
        direction = randomAngle + (160.0 + Math.random()*40.0).degrees

        val speed = 1.0 + Math.random()*2.0
        speedVector = vec(speed, direction)
    }

    override fun update(delta: Double) {

        // This is doing some vector maths to make the position change according to the speed
        val newPosition = vec(position) + speedVector*delta

        // If the position gets too far away, then move it back to the startingPosition
        if (newPosition.r > travelDistance) {
            position.set(startingPosition)
        } else {
            position.set(newPosition)
        }

    }

    override fun render(draw: Drawer) {
        draw.inView.red.rectangle()
    }
}
```

This enemy scene has more complex logic and it is making use of vector maths. Besides the more complicated logic, it is effectively the same as the `Player` scene and it is rendered in the same way.

Now an array of enemies can be added to the `PlayScene` and we can add logic to check if the player has touched any of the enemies

```
class PlayScene : WorldScene() {
    private val player = addScene(Player())

    // Add 10 enemies to the scene
    private val enemy = Array(10) { addScene(Enemy()) }

    override fun update(delta: Double) {
        // Check if any of the enemy views intersect the player view
        enemy.fori {
            if (player.view.intersects(it.view)) {
                gameOver()
            }
        }
    }

    private fun gameOver() {
        // TODO: Implement Game over logic
    }
}
```
> **Note** the use of `enemies.fori { }` here. That is a function from the game engine which is actually more efficient than most in built for each loops. A typical for each loop in Java and, thus, in Kotlin will always create an `Iterable` object. We generally want to avoid creating new objects inside the game loop because it could end up giving the garbage collector a lot of work. This `fori` method is doing a normal for i loop in the background but it adapts to work in a similar fashion to a for each loop. Be mindful that this is only faster for collections with random access, things like linked lists or hash sets could potentially be a lot less efficient using this method.
 
The next thing to do in our little game is to implement the game over logic. We will pause the game play logic and create and add a `GameOverScene` to the `PlayScene`. It would be equally valid to just change the main scene to this new `GameOverScene`, however, it might look better to have the `PlayScene` still showing in the background of the `GameOverScene`

First the `PlayScene` with the updated game over logic:

```kotlin
class PlayScene : WorldScene() {
    private val player = addScene(Player())
    private val enemy = Array(10) { addScene(Enemy()) }

    // Add a boolean flag for checking if the game has finished
    private var gameOver = false

    override fun update(delta: Double) {
        if (!gameOver) {
            enemy.fori {
                if (player.hasHit(it)) {
                    gameOver()
                }
            }
        }
    }

    private fun gameOver() {
        gameOver = true
        pauseSprites()
        addScene(GameOverScene())
    }

    // Pause the game in its current state
    private fun pauseSprites() {
        player.paused = true
        enemy.fori { it.paused = true }
    }
}
```

The only extra thing that is needed now is to create a class called `GameOverScene`:

```kotlin
class GameOverScene : UIScene(2) {
    private val keyboard = Keyboard.create()

    private val fadeIn = addAnimation(2.0, AnimationFormulas.linear(0.0, 1.0))

    init {
        fadeIn.play()
    }

    override fun update(delta: Double) {
        if (keyboard.R.hasBeenPressed) {
            setNewMainScene { PlayScene() }
        }
    }

    override fun render(draw: Drawer) {
        draw.centered.ui.red.alpha(0.6 * fadeIn.value).rectangle(0.0, 0.0, camera.width, camera.height)
        draw.centered.black.alpha(fadeIn.value).text("GAME OVER", 1.5, 0.0, 0.0)
        draw.centered.black.alpha(fadeIn.value).text("Press R to restart", 0.5, 0.0, -3.0)
    }
}
```

One of the most notable things here is the `addAnimation()` line. `addAnimation()` is a convenience method, under the hood it is simply calling: `addProcess(AnimationFormula(2.0, AnimationFormulas.linear(0.0, 1.0)))`. By this you can see that the animation is in fact being added as a child process. Actually, it is an `Updateable` ([mentioned above](#Scenes-vs-Processes-vs-Updateables)) because an animation does not need to have its own children.

This animation is not a frame by frame animation. It instead animates a value based on the formula that was passed in. In this case `fadeIn.value` will animate linearly from 0.0 to 1.0 over the course of 2 seconds once `fadeIn.play()` is called. More details about animations can be found in the [[Animations]] section

This `fadeIn` value is used to animate an overlay so that the overlay 'fades in' from transparent to semi-transparent.

Another thing to note is that a value of 2 was passed in to the super class. This value is the `order` parameter and it dictates what order the scene should be updated and rendered in regards to the other scenes. Because this scene will be an overlay, the order parameter should be higher than the other scenes in `PlayScene` so that it gets rendered over them. Setting `order` to a negative value would make the scene render behind `PlayScene`

Pressing 'R' in this game over scene will create a new instance of `PlayScene` so that the user can start again if they wish

## Adding Exclusively Active Scenes

Scenes can be activated and deactivated by setting their `active` variable to true or false. Being inactive means that the scene does not update or render. Something that is very useful is to have a set of scenes such that only one of them is active at any given time. This means that if one scene in this set is activated, all the other scenes in the set become inactive. To make use of this feature `addExclusivelyActiveScenes()` should be used instead  of `addScene()`

```kotlin
val setOfScenes = addExclusivelyActiveScenes(scene1, scene2, scene3)
```

In the above scenario, only one scene out of `scene1`, `scene2` or `scene3` can be active at any given time. A reference to the currently active scene can be obtained from `setOfScenes.active`, note that this active variable is a nullable type because it is still possible for all scenes to be inactive.

Why would one need to use exclusively active scenes? Having a set of scenes in which only one is guaranteed to be active can be very useful when a scene or a sprite has a 'state', for example, you might have a character who is walking and then the player presses the jump button and now the character is jumping. This means the walking logic and render of the walk animation has to stop and the jump logic and rendering takes over instead. It is very useful to know that setting the jump state to active will necessarily mean that the walk state is inactive.

Let's add some features to the above game that will require the use of exclusive activation. Let's maybe add an ability to the player that they can turn 'invisible' for two seconds and the enemies cannot hit them in that time

To do this we will add two 'states' to the player state, one will be the same as the normal state and will simply render a blue square. The other will allow for invisibility in which the square will be rendered at a lower alpha value and it will no longer process interactions with the enemies.

A good way to do this is to create an abstract class called `PlayerState`, the walking state and invisibility state will extend from this

```kotlin
abstract class PlayerState(private val player: Player) : MovingSprite() {
    override val position: DynamicVector
        get() = player.position
    override val view: View
        get() = player.view

    abstract fun hasHit(enemies: Array<Enemy>): Boolean

    fun hasHit(enemy: Enemy) = view.intersects(enemy.view)
}
```

This sets it up such that the states will have the same view and position as the player.

Next we will create the two implementations of this class

```kotlin
class WalkingState(player: Player) : PlayerState(player) {
    override fun hasHit(enemies: Array<Enemy>): Boolean {
        enemies.fori {
            if (hasHit(it)) {
                return true
            }
        }
        return false
    }

    override fun render(draw: Drawer) {
        draw.inView.blue.rectangle()
    }
}

class InvisibilityState(player: Player) : PlayerState(player) {
    private val invisibilityTimeLimit = 2.0
    private val rechargeTime = 5.0

    private var activeStart = Timer.now
    private val activeTimer : Double
        get() = Timer.now - activeStart

    private var activeEnd = activeStart - rechargeTime
    private val inactiveTimer : Double
        get() = Timer.now - activeEnd

    // The player can't get hit while invisible so set this to always return false
    override fun hasHit(enemies: Array<Enemy>) = false

    override fun update(delta: Double) {
        if (activeTimer >= invisibilityTimeLimit) {
            active = false
            activeEnd = Timer.now
        }

        if (inactiveTimer < rechargeTime) {
            active = false
            return
        }
    }

    override fun render(draw: Drawer) {
        // Draw the same rectangle as usual but this time set the alpha to 0.3 to give the effect of invisibility
        draw.inView.blue.alpha(0.3).rectangle()
    }

    // This is overridden from Process, it will be called whenever active is set to true
    override fun activated() {
        activeStart = Timer.now
    }
}
```

The walking state is quite simple, it just does what we were doing in the `Player` class before. The invisibility class has more complex logic.

At the top of the class there are a few private variables for keeping track of the timers. We want to time how long invisibility has been switched on and also keep track of the recharge or cooldown time for the invisibility. To say it more succinctly, we are keeping track of both how long this class has been active and how long it has been inactive.

If the active timer goes above the allowed invisibility time then set this scene to be inactive, that will automatically have the effect of making the `WalkingState` active again. Similarly, if the cooldown timer has not been reached and this scene is set to active, it will immediately be set back to inactive the first time that `update()` is called.

There are a few changes to make to the `Player` class

```kotlin
class Player : MovingSprite(), Inputs by Inputs.create() {
    private val speed = 2.0

    // Do not add the scenes here, just instantiate them
    private val walkingState = WalkingState(this)
    private val invisibilityState = InvisibilityState(this)

    // The scenes are added to this scene when this method is called and they are set to be exclusive
    private val states = addExclusivelyActiveScenes(walkingState, invisibilityState)

    override fun update(delta: Double) {
        if (keyboard.space.hasBeenPressed) {
            invisibilityState.active = true
        }

        if (keyboard.up()) {
            position.y += delta * speed
        }
        if (keyboard.down()) {
            position.y -= delta * speed
        }
        if (keyboard.left()) {
            position.x -= delta * speed
        }
        if (keyboard.right()) {
            position.x += delta * speed
        }
    }

    // Call the method of the currently active state
    fun hasHit(enemies: Array<Enemy>) = states.active.hasHit(enemies)

}
```

 The `update()` method in `PlayScene` is the only thing left requiring a change. We just need to call the `hasHit()` method instead of what was being called before

```kotlin
override fun update(delta: Double) {
    if (!gameOver) {
        if (player.hasHit(enemy)) {
            gameOver()
        }
    }
}
```

Again the full source code for the game can be found [here](https://github.com/DominicDolan/Mechanica/blob/develop/samples/src/main/kotlin/com/mechanica/engine/samples/scenes/MiniGame.kt). Now that the basic structure of the game has been set up, you can experiment with adding or adjusting the gameplay. It shouldn't be too difficult to add another ability to the player, for example. Or make the enemy's movement less predictible. You could try adding some UI elements in another `UIScene`
