StageSceneEditor is a class that makes using VisSceneEditor with scene2d easier.

[Scene2d.ui example](https://github.com/kotcrab/VisSceneEditorExamples/blob/master/core/src/pl/kotcrab/vis/sceneeditor/example/scene2d/ExampleScene2dUI.java)

Constructor takes Stage instead of OrthographicCamera.

Calling **add (Actor a, String identifier)** method will also add Actor to stage.

### scene2d.ui

When you want to use it when creating scene2d.ui call:
```java
stageSceneEditor.registerScene2dUIAccessors (boolean activeAutoSizeLists)
```
It will register all built-in scene2d.ui accessors. also if parameter is true it will automaticly sets all added Lists size to 200, 200. All added SelectBoxes will have width set to 200. This will only happen for new added objects, after adding objects calling **stageSceneEditor.load()** will override previously set vales. Changing size of this components is required because they don't do it automatically if absolutely positioned.