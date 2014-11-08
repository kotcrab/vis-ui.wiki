VisUI was created as a submodule for VisSceneEditor, now it can be also used as standalone library. VisUI allows to create nice looking UI in LibGDX using scene2d.ui. Library contains scene2d.ui skin and UI components classes to provide some extra functionality like focus borders, background change on over and click, etc.

![VisUI screenshot](http://dl.kotcrab.pl/img/vis/visui.png)

##Adding VisUI to your projects

Open build.gradle in project root, please reffer to [LibGDX documentaion](https://github.com/libgdx/libgdx/wiki/Dependency-management-with-Gradle) if you don't know how to mange dependcies with Gradle.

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

##Modifying VisUI skin