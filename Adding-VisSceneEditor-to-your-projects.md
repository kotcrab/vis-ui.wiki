[[link]]
(NOTE: VisSceneEditor is not yet in Central Repository, I have to wait for Libgdx 1.0 release. This page is written for feature)

VisSceneEditor is in Maven Central Repository, that mean you can use easily add it to your Libgdx gradle projects, alternatively you can use jar's files.

Jar files
=========
[Download jar's files](http://dl.kotcrab.pl/libgdx/tools/vis-scene-editor/)

Gradle
======
Open build.gradle in located in your root project, find **project(":core")**, and add **compile "pl.kotcrab.vis:VisSceneEditor:0.0.1"**. Version number can be changed.

It should look like this
```Groovy
project(":core") {
    apply plugin: "java"
    
    dependencies {
        compile "com.badlogicgames.gdx:gdx:$gdxVersion"
        compile "pl.kotcrab.vis:VisSceneEditor:0.0.1"
    }
}
```
Save file and refresh dependencies