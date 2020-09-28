# Mechanica's Use of Inline Classes

Mechanica makes use of Kotlin's [Inline Classes](https://kotlinlang.org/docs/reference/inline-classes.html#inline-classes) to improve efficiency without losing functionality. Inline classes are a way of wrapping primitives without boxing. Using these inline classes has the effect of being able to create "objects" inside of the game loop, something that is usually considered very inefficient.

Some of these inline classes are denoted by the word 'Inline' before the class name. The primary ways that inline classes are used is for `InlineVector`, `InlineColor` and `Angle`.

## InlineVector
Probably the most common inline class that is used. This class wraps a `Long` value. A `Long` value is 8 bytes and a `Float` is 4 bytes. With this, the first 4 bytes of the `Long` can represent the `x` value in the vector and the last 4 bytes can represent the `y` value.

An `InlineVector` can be created by simply using `vec()`

```kotlin
val vector = vec(1.2, 2.3)
```

Because of the way inline classes work, if an `InlineVector` is passed into a function which takes a `Vector` as a parameter instead of an `InlineVector`, the vector will get boxed and our efficiency advantages will be lost. For this reason, many of the functions that take vectors also have an overloaded function which takes an `InlineVector`. Thus, boxing can be avoided.

It is recommended to always do vector maths using `InlineVector` instead of other types of vectors. This is because vector maths is usually needed inside the game loop where inline classes should be used anyway. A non inline version of `Vector` can be cast to `InlinVector` using `vec()`.

```kotlin
val dynamicVector = DynamicVector.create(1.0, 2.0)
val inlineVector = vec(3.0, 4.0)

val vectorSum = vec(dynamicVector) + inlineVector
```

> **Note:** The `Vector` interface defines the `x` and `y` values as doubles. This means that using `InlineVector`, which uses 4 byte floats, does not have the full resolution of a double.

## InlineColor

This also wraps a `Long` value. Since each of the values of red, green, blue and alpha only need to represent values between 0 and 255, it makes sense to split the 8 bytes of a long into 4 sets of 2 bytes. This also means that the `Long` that is wrapped is the same as the hexadecimal representation of that color, eg. 0xFF0000FF for red (sometimes written as #ff0000ff)

In a similar way to `InlineVector`, An `InlineColor` can be created by calling either `hex()` or `rgba()`

```kotlin
val red1 = hex(0xFF0000FF)
val red2 = rgba(1.0, 0.0, 0.0, 1.0)
```

## Angle

Unlike the previous classes the `Angle` class is an interface and not an inline class. It is `Degree` and `Radian` that are inline classes, both of which implement `Angle`. This simply has the effect that functions that take angles as a parameter know what units they are dealing with.

To create either degrees or radians, there is an extension function that can be used:

```kotlin
val angle1 = 20.degrees
val angle2 = 3.14.radians

val sumInDegrees = angle1 + angle2.toDegrees()

println(sumInDegrees) // Prints 199.90874767107852
```