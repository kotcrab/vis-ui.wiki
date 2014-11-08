VisUI was created as a submodule for VisSceneEditor, now it can be also used as standalone library. VisUI allows to create nice looking UI in LibGDX using scene2d.ui. Library contains scene2d.ui skin and UI components classes to provide some extra functionality like focus borders, background change on over and click, etc.

![VisUI screenshot](http://dl.kotcrab.pl/img/vis/visui.png)

##Adding VisUI to your projects

Open build.gradle in project root, please reffer to [LibGDX documentaion](https://github.com/libgdx/libgdx/wiki/Dependency-management-with-Gradle) if you don't know how to mange dependcies with Gradle. Alternaitvly JAR can be downloaded from [Maven repository](http://search.maven.org/#search|ga|1|pl.kotcrab.vis%20vis-ui).

In **ext** section under **allprojects** add:
```grovy
visuiVersion = '0.0.2'
```

**Core dependency:**
```groovy
compile "pl.kotcrab.vis:vis-ui:$visuiVersion"
```


**HTML dependency:**
```groovy
compile "pl.kotcrab.vis:vis-ui:$visuiVersion:sources"
```

Refresh dependencies.

##Usage

Using VisUI is pretty simple, call:
```java
VisUI.load();
```
to load the UI skin, if you want to unload it call:
```java
VisUI.dispose();
```

Create your UI like always, for extra skin features you have to use Vis components instead of standard scene2d.ui:

| Vis           | Standard scene2d.ui |
| ------------- | ------------------- |
| VisLabel      | Label               |
| VisCheckBox   | CheckBox            |
| VisList       | List                |
| VisProgressBar| ProgressBar         |
| VisRadioButton| RadioButton         |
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


##Modifying VisUI skin