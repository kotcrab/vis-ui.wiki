_Since VisUI 1.0.2 `NumberSelector` is intended to be replaced by [[Spinner]]_

![Number selector](http://dl.kotcrab.com/github/vis/numberselector.png)

[Number selector](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/NumberSelector.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/NumberSelector.java) allows user to select number between specified values. User can change current number via buttons, mouse wheel and via entering the number by keyboard.

Example usage:
``` Java
//initial value: 0, min value: 0, max value: 100, step: 1
NumberSelector selector = new NumberSelector("number selector:", 0, 0, 100, 1);
selector.addChangeListener(new NumberSelectorListener() {
	@Override
	public void changed (float number) {
		//do something on change
	}
});
```