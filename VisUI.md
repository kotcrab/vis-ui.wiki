VisUI was created as a submodule for VisSceneEditor, now it can be also used as standalone library. VisUI allows to create nice looking UI in LibGDX using scene2d.ui. Library contains scene2d.ui skin and UI widget classes to provide some extra functionality like focus borders, background change on over and click, etc. **This is not an UI editor, it is a skin that can be used instead of LibGDX default one.**

VisUI is licensed under Apache2 license.

#####[Web demo!](http://vis.kotcrab.pl/demo/ui)

![VisUI screenshot](http://dl.kotcrab.pl/img/vis/visui.png)

##Adding VisUI to your project

Please refer to [LibGDX documentaion](https://github.com/libgdx/libgdx/wiki/Dependency-management-with-Gradle) if you don't know how to mange dependcies with Gradle. Alternatively JAR can be downloaded from [Maven repository](http://search.maven.org/#search|gav|1|g%3A%22pl.kotcrab.vis%22%20AND%20a%3A%22vis-ui%22).

Open build.gradle in project root.
In **ext** section under **allprojects** add:
```grovy
visuiVersion = '0.2.0'
```

**Core dependency**
```groovy
compile "pl.kotcrab.vis:vis-ui:$visuiVersion"
```


**HTML dependency**
```groovy
compile "pl.kotcrab.vis:vis-ui:$visuiVersion:sources"
```

Refresh Gradle dependencies.

**GdxDefinition.gwt.xml** and **GdxDefinitionSuperdev.gwt.xml** (only if you are using HTML)
```xml
<inherits name='pl.kotcrab.vis.vis-ui' />
```

## LibGDX compatiblity
Table bellows shows what version of LibGDX you need for selected version of VisUI.

| LibGDX        | VisUI               |
| ------------- | ------------------- |
| 1.4.1         | 0.2.0 and older     |
| 1.5.0         | 0.3.0-SNAPSHOT      |

##Usage

Using VisUI is pretty simple, to load the skin call:
```java
VisUI.load();
```
if you want to unload it call:
```java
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

##Modifying VisUI skin
I added [raw skin files](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/ui_skin_raw) if you would like to modify it. After you pack it using LibGDX texture packer, add it to your project with [uiskin.json and default.fnt](https://github.com/kotcrab/VisSceneEditor/tree/master/UI/src/pl/kotcrab/vis/ui) and load it by calling:
```java
VisUI.load(Gdx.files.iternal("path/to/your/modifed/files/uiskin.json"))
```