VisUI allows to create nice looking UI in LibGDX using scene2d.ui. Library contains scene2d.ui skin, useful widgets like color picker and file chooser, it also contains modified scene2d.ui widgets to provide some extra functionality like focus borders, background change on over and click, etc. **This is not a UI editor**

VisUI is licensed under Apache2 license meaning that you can use it for free in both commercial and non-commercial projects.

##### See what's new in [VisUI 0.7.3](http://kotcrab.com/blog/2015/04/25/visui-073-released/)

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
visuiVersion = '0.7.3'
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

**NOTE:** From version 0.4.0 VisUI is in ``com.kotcrab`` package, if you are updating from older version you will have to change your Gradle dependencies and imports. Also if you are using GWT update ``GdxDefinition.gwt.xml`` and ``GdxDefinitionSuperdev.gwt.xml`` files.

## LibGDX compatibility
Table bellows shows what version of LibGDX you need for your version of VisUI.

| VisUI              | LibGDX              |
| ------------------ | ------------------- |
| 0.3.0              | 1.5.0               |
| 0.4.1              | 1.5.2               |
| 0.5.1              | 1.5.3               |
| 0.6.1              | 1.5.4               |
| 0.7.2              | 1.5.5               |
| 0.7.3              | 1.5.6               |
| 0.7.4-SNAPSHOT     | 1.5.6               |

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
| VisTextField  | TextField           |
| VisTree       | Tree                |
| VisWindow     | Window              |
| VisTable      | Table               |

All VisUI widgets constructors do not have Skin argument, they are using VisUI.skin field.

##VisTable
VisTable allows to easily set default spacing for vis components, construct it like this:
```
VisTable table = new VisTable(true);
```

VisTable also allows adding vertical and horizontal separators to table:
```java
table.addSeparator() //horizontal
table.addSeparator(true) //vertical
```

##Default title align
Default title align for VisWindow and VisDialog is `Align.left` this can be changed by calling:
```java
VisUI.setDefualtTitleAlign(int align)
```
Calling this method does not affect windows that have been already created.

##Modifying skin
[Raw skin files](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/ui_skin_raw) are available if you would like to modify them. After you pack them using LibGDX texture packer, add generated atlas to your project with [uiskin.json, default.fnt and font-small.fnt](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/src/com/kotcrab/vis/ui) and load it by calling:
```java
VisUI.load(Gdx.files.iternal("path/to/your/modified/files/uiskin.json"))
```

## IRC Server
If you need help, have an idea or you want to report a bug then join our IRC server: **#vis** on **irc.kotcrab.com** or click [here](irc.kotcrab.com) for online IRC client. Please note that I (Kotcrab) may not be always available there.