[![Build Status](http://kotcrab.com:8080/buildStatus/icon?job=visui)](http://kotcrab.com:8080/job/visui/)

VisUI allows to create nice looking UI in LibGDX using scene2d.ui. Library contains scene2d.ui skin, useful widgets like color picker and file chooser, it also contains modified scene2d.ui widgets to provide some extra functionality like focus borders, background change on over and click, etc. **This is not a UI editor**

VisUI is licensed under Apache2 license meaning that you can use it for free in both commercial and non-commercial projects.

##### See what's new in [VisUI 0.9.2](http://kotcrab.com/blog/2015/11/03/visui-092-released/)

##### [CHANGES](https://github.com/kotcrab/VisEditor/blob/master/UI/CHANGES) file (definitely read before updating!)

#####[Web demo!](http://vis.kotcrab.com/demo/ui)

![VisUI screenshot](http://dl.kotcrab.pl/github/vis/visui2.png)
[Bigger screenshot](http://dl.kotcrab.pl/github/vis/visui2.png)

##Adding VisUI to your project

Please refer to [LibGDX documentaion](https://github.com/libgdx/libgdx/wiki/Dependency-management-with-Gradle) if you don't know how to mange dependencies with Gradle. Alternatively JAR can be downloaded from [Maven repository](http://search.maven.org/#search|gav|1|g%3A%22com.kotcrab.vis%22%20AND%20a%3A%22vis-ui%22). If you are creating new project, you can use gdx-setup to automatically add VisUI for you. (press 'Show Third Party Extension' button)

#### Manual Gradle setup: 
Open build.gradle in project root.
In ``ext`` section under ``allprojects`` add:
```grovy
visuiVersion = '0.9.3'
```

**Core dependency**
```groovy
compile "com.kotcrab.vis:vis-ui:$visuiVersion"
```

**HTML dependency**
```groovy
compile "com.kotcrab.vis:vis-ui:$visuiVersion:sources"
```

Refresh Gradle dependencies.

``GdxDefinition.gwt.xml`` and ``GdxDefinitionSuperdev.gwt.xml`` (only if you are using HTML)
```xml
<inherits name='com.kotcrab.vis.vis-ui' />
```

**NOTE for NetBeans users:** If you are targeting Android you must disable Android Lint in your `build.gradle` file:
```groovy
android {
    lintOptions {
        abortOnError false
    }
}
```
This is because NetBeans invokes Lint before building your project and it will find AWT imports in FileChooser (which is desktop only but Lint doesn't know that). If you don't do it you will get build errors.

## LibGDX compatibility
Table bellows shows what version of LibGDX you need for your version of VisUI.

| VisUI              | LibGDX              |
| ------------------ | ------------------- |
| 0.7.5              | 1.5.6               |
| 0.7.6              | 1.6.0               |
| 0.7.7              | 1.6.1               |
| 0.8.0              | 1.6.3               |
| 0.8.2              | 1.6.4               |
| 0.9.0              | 1.6.5               |
| 0.9.1              | 1.7.0               |
| 0.9.2              | 1.7.1               |
| 0.9.3              | 1.7.1               |
| 0.9.4-SNAPSHOT     | 1.7.1               |

Using not matching versions may cause runtime exceptions.
##### [CHANGES](https://github.com/kotcrab/VisEditor/blob/master/UI/CHANGES) file (definitely read before updating!)

##Usage

Using VisUI is pretty simple, to load or unload the skin call:
```java
VisUI.load();
VisUI.dispose();
```

Create your UI like always, for extra skin features you have to use Vis widgets instead of standard scene2d.ui:

| VisUI         | Standard scene2d.ui |
| ------------- | ------------------- |
| VisLabel      | Label               |
| [LinkLabel](https://github.com/kotcrab/VisEditor/wiki/LinkLabel) | -                    |
| VisCheckBox   | CheckBox            |
| VisList       | List                |
| VisProgressBar| ProgressBar         |
| VisRadioButton| -                   |
| VisScrollPane | ScrollPane          |
| VisSelectBox  | SelectBox           |
| VisSlider     | Slider              |
| VisSplitPane  | SplitPane           |
| VisTextArea   | TextArea            |
| VisTextButton | TextButton          |
| VisImageTextButton | ImageTextButton |
| VisImageButton | ImageButton        |
| VisTextField  | TextField           |
| [[VisValidableTextField]] | -       |
| VisTree       | Tree                |
| VisWindow     | Window              |
| VisTable      | Table               |
| [[DragPane]]  | -                   |
| [[TabbedPane]]    | -               |
| [[NumberSelector|Number selector]] | - |
| [[CollapsibleWidget]] | -          |

All VisUI widgets constructors do not have Skin argument, they are using VisUI.skin field.

### VisTable
VisTable allows to easily set default spacing for vis components, construct it like this:
```
VisTable table = new VisTable(true);
```

VisTable also allows adding vertical and horizontal separators to table:
```java
table.addSeparator() //horizontal
table.addSeparator(true) //vertical
```

### Using different `SkinScale`s
Default VisUI skin can be too small for high resolution screens or mobile devices, in that case you can load a upscaled skin version simply by calling:
```
VisUI.load(SkinScale.X2);
```

### Internal classes
Classes inside `com.kotcrab.vis.[...].internal` packages are considered private and aren't part of public API. Changes to that classes won't be listed in change log.

### Default title align
Default title align for VisWindow and VisDialog is `Align.left` this can be changed by calling:
```java
VisUI.setDefualtTitleAlign(int align)
```
Calling this method does not affect windows that have been already created.

##Modifying skin
[Raw skin files](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/assets-raw) are available if you would like to modify them. After you pack them using LibGDX texture packer, add generated atlas to your project with [uiskin.json, default.fnt and font-small.fnt](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/src/com/kotcrab/vis/ui) and load it by calling:
```java
VisUI.load(Gdx.files.iternal("path/to/your/modified/files/uiskin.json"))
```
Since VisUI 0.7.7 `uiskin.json` is generated from USL file, you may consider using USL if you want to extend existing VisUI styles. [Read more](https://github.com/kotcrab/VisEditor/wiki/USL)

## See also
* [VisEditor](http://vis.kotcrab.com/) - open source 2D game level editor made using VisUI
* [gdx-lml-vis](https://github.com/czyzby/gdx-lml-vis) - VisUI extension for [gdx-lml](https://github.com/czyzby/gdx-lml), LibGDX Markup Language for UI - [web demo](http://vis.kotcrab.com/demo/lml/)