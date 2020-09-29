# Resource Management

Getting hold of a resource is very simple in Mechanica it is done using the `Res` singleton which has the ability to return `Resource` objects

## Basic Usage

```kotlin
// For any resource in the "resource" directory. "resources/some/folder/file.txt"
val file1 = Resource("some/folder/file.txt")

// For a file in the "resource/res" folder. "resources/res/other/folder/file2.txt"
val file2 = Res.invoke("other/folder/file2.txt") // Or simply Res("other/folder/file2.txt")

// For a png image in the "res/images" folder. "resources/res/images/some-image.png"
val image = Res.image("some-image")

// For an ogg audio file in the "res/audio" folder. "resources/res/audio/some-sound.ogg"
val image = Res.audio("some-sound")
```

## Using Res

Creating a `Resource` object can be done by simply passing a file path into the resource: `val resource = Resource("any/file/path")`. However, ther is also the `Res` object for making things a little bit more convenient. `Res` only manages files and directories inside of the "resources/res" directory.
Res.image("some-image") can then be used to access a file inside the "resources/res/images" directory. Not that this will also add ".png" to the end of the file name becuase it knows that it is dealing with images. There are other such getters for other file types:

* `Res.image` for png images in "res/images"
* `Res.audio` for ogg files in "res/audio"
* `Res.font` for ttf files in "res/fonts"
* `Res.svg` for svg files in "res/svg"
* `Res.animations` for a directory full of png images in "res/animations"

> **Note:** It is possible to give a different file extension and it will be understood. Example: `Res.image("some-image.jpg")` will still work. It will notice that the file name already has an extension. This works by looking for a period in the file name. Unfortunately, this also has the effect that there might be odd behaviour for files with a period already in them. Example: `Res.image("image1.some-image")`, `Res` will now think the "some-image" is the file extension so for cases where there is a period in the file name the full file name should be used. Example: `Res.image("image1.some-image.png")`

Since these are technically getters, it is also possible to use getter syntax (square brackets). Example: `Res.image["some-image"]`

## Directories

It is possible to get a handle on directories instead of a file. Example: `ResourceDirectory("some/directory")`. This is exactly what `Res.animations` returns because an animation (for our purposes) is made up of many files.

## JAR Files and external files

When a Java program (or JVM/Kotlin) is compiled for distribution, all the resource files are packaged within the JAR along with all the compiled class files. When one of these resource files is accessed and read, there are a few extra things that need to be considered. Most of the time, the `Res` and `Resource` objects take care of this automatically. They will try to get JAR resources when they are being called from a JAR and they will try to get ordinary file resources otherwise.

Sometimes reading or writing to a file outside of the JAR is required. This is where external resources come in. Using `ExternalResource`, `ExternalDirectory` or `Res.external` will always try to access files that are outside of the JAR no matter what the state of the calling code is.. This is useful for creating files that you might want to write to since it is not possible to write to a file within a JAR.
