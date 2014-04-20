In edit mode you can adjust position, rotation and scale. To move object just click and drag it, you can hold Left Ctrl to move it precisely. To scale object use small rectangle in the upper right corner, you can hold Left Shift to scale with keeping object ratio. To adjust rotation use circle above the object (you must select it to make it visible). You can hold Left Shift to snap to values.

When you exit edit mode you will be asked that you want to save changes. You can also save in any moment pressing Ctrl+S. Next time when you load your game all properties of objects will be restored.

Editor support undo and redo. Use Ctrl+Z and Ctrl+Y

Hold right mouse button and drag for multiple object selection.

When you select an object or multiple objects you can press X, Y, W(idth), H(eight), R(otation) to manually input value from keyboard. When editing width or height shift can be pressed to lock ratio.

![Screenshot](http://dl.kotcrab.pl/github/vis/visinputkeyboard.png)

Camera can be moved and zoomed in, out. When you want to restore camera to it's original properties press F2, this is done automatically when exiting edit mode. Camera can be locked using F1. When you hold Alt key, no object can be selected.

F3 key allow to reset object size (this may not work for all objects, depends on accesor implementation). F4 hides objects outlines.

When you accidentally close your game without saving, you will have last chance to save scene data, input in console 'Y' if you want to save it or 'N' if not. This function can be disabled.

All key biddings and other options can be changes using SceneEditorConfig, see [[Configuration]] for more details.