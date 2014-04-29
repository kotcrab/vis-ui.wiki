**(NOTE: VisSceneEditor is not yet in Central Repository, I have to wait for ~~Libgdx 1.0 release~~ adding it to Central repo. This page is written for feature)**

VisSceneEditor is in Maven Central Repository, that mean you can use easily add it to your Libgdx gradle projects, alternatively you can use jar's files.

###Jar files

[Download jar's files](http://dl.kotcrab.pl/libgdx/tools/vis-scene-editor/)

### Gradle

Open build.gradle in located in your root project, find **project(":core")**, and add **compile "pl.kotcrab.vis:VisSceneEditor:0.0.1"**. Version number can be changed.

It should look like this:
```Groovy
project(":core") {
    apply plugin: "java"
    
    dependencies {
        compile "com.badlogicgames.gdx:gdx:$gdxVersion"
        compile "pl.kotcrab.vis:VisSceneEditor:0.0.1"
    }
}
```
Save file and refresh dependencies.

## GWT/HTML
VisSceneEditor supports GWT/HTML, you must add module info to gwt.xml file in your HTML project. Find files: **GdxDefinition.gwt.xml, GdxDefinitionSuperdev.gwt.xml** (if you're using Gradle) add this line to both of this files:
```
<inherits name='pl.kotcrab.vis.VisSceneEditor' />
```

## Desktop project
Next things must be only done for desktop project, and only when you want to use edit mode, it's not required for loading saved scene data!

Add to your DesktopLauncher.java class:
```java
SceneEditorConfig.desktopInterface = new DesktopHandler();
```

Why? Because this class contains methods that can't be converted to JavaScript by GWT, DesktopHandler class is included in library, but is excluded when GWT is converting classes. It must be set from Libgdx desktop project.

## Dekstop project launch configuration
Last thing you have to do is tell SceneEditor where the assets folder is, to do this open desktop launch configuration settings in your IDE, find VM arguments section and add:
```
-Dvis.assets=path/to/project/android/assets/
```

For example (on Windows):
```
-Dvis.assets=E:\Git\VisSceneEditorExamples\android\assets\
```
