_This article applies to VisUI 1.0.2_

![Spinner](http://dl.kotcrab.com/github/vis/numberselector.png)

[Spinner](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/spinner/Spinner.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/spinner/Spinner.java) allows user to select number or object between specified values. User can change current object via buttons, mouse wheel and via entering it by keyboard.

Example usage:
``` Java
//initial value: 10, min value: 5, max value: 20, step: 2
final IntSpinnerModel intModel = new IntSpinnerModel(10, 5, 20, 2);
Spinner intSpinner = new Spinner("int spinner", intModel);

intSpinner.addListener(new ChangeListener() {
	@Override
	public void changed (ChangeEvent event, Actor actor) {
		System.out.println("changed int spinner to: " + intModel.getValue());
	}
});
```

#### More examples

Floats using `BigDecimal`:
```java
new Spinner("float", new FloatSpinnerModel("1", "0", "10", "0.5", 2))
```

Float using `SimpleFloatSpinnerModel` (where small number are used and high precision is not required):
```java
new Spinner("simple float", new SimpleFloatSpinnerModel(10f, 5f, 20f, 1.5f, 1))
```

Custom object array:
```java
Array<String> stringArray = new Array<String>();
stringArray.add("a");
stringArray.add("b");
stringArray.add("c");
stringArray.add("d");
stringArray.add("e");
final ArraySpinnerModel<String> arrayModel = new ArraySpinnerModel<String>(stringArray);
Spinner arraySpinner = new Spinner("array", arrayModel);

arraySpinner.addListener(new ChangeListener() {
	@Override
	public void changed (ChangeEvent event, Actor actor) {
		System.out.println("changed array spinner to: " + arrayModel.getCurrent());
	}
});
```