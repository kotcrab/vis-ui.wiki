[`VisValidatableTextField`](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/VisValidatableTextField.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/VisValidatableTextField.java) is a text field that input can be validated, input validation is done by implementation of `InputValidator`. Text field can have any number of validators, if any of them return that input is invalid, field border is changed to red. [Demo](http://dl.kotcrab.com/github/vis/valiabletextfield.gif)

Demo source:
```java
//field creation
textField = new VisValidatableTextField(new IntegerValidator());

//validator implementation
public class IntegerValidator implements InputValidator {
	@Override
	public boolean validateInput (String input) {
		try {
			Integer.parseInt(input);
			return true;
		} catch (NumberFormatException e) {
			return false;
		}
	}
}
```

### Built-in validators

The following validators are located in `Validators` class: (since VisUI 0.6.0)

* `IntegerValidator`
* `FloatValidator`
* `GreaterThanValidator` (may also be used as greater or equal)
* `LesserThanValidator` (may also be used as lesser or equal)

One instance of validator may be shared between text fields. You can use static final fields `Validators.INTEGERS` and `Validators.FLOATS`.