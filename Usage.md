**See [[Project setup]] first!**

1.Create SceneEditor, register accessors and add your objects:
```java
bush1 = new Sprite(bushTexture);
bush2 = new Sprite(bushTexture);
net1 = new Sprite(netTexture);
net2 = new Sprite(netTexture);
		
sceneEditor = new SceneEditor(Gdx.files.internal("scene.json"), camera, App.DEV_MODE);
sceneEditor.registerAccessor(new SpriteAccessor());
sceneEditor.add(bush1, "bush1").add(bush2, "bush2").add(net1, "net1").add(net2, "net2");
sceneEditor.load();
```

```java
sceneEditor = new SceneEditor(Gdx.files.internal("scene.json"), camera, true);
```
Constructor takes location of a scene file, an OrthograhicCamera, the last argument is a 'enableEditMode' flag. If true editor will allow you to edit objects, if false all editing features will be disabled. When you are publishing your game this should be set to false. This will automatically set to false if not running on desttop.

If scene files does not exist it will be created when saving.

All added objects must have their unique identifier.

3.Call sceneEditor.render() in your render() method. <br>
4.Call sceneEditor.dispose() in your dispose() method. <br>
5.Call sceneEditor.resize() in your resize() method. <br>

[Full example](https://github.com/kotcrab/VisSceneEditorExamples/blob/master/core/src/pl/kotcrab/vis/sceneeditor/example/scene/ExampleScene.java) <br>

SceneEditor automatically attaches its InputProcessor, if you change current InputProcessor you will have to call:
```java
sceneEditor.attachInputProcessor();
```
<br>
To enable or disable editing use:
```java
sceneEditor.enable();
sceneEditor.disable();
```
(or you can press F11 to toggle edit mode)

See [[Edit mode]] for how to use editor.