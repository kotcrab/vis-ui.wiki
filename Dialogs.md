[Dialogs](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/util/dialog/Dialogs.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/util/dialog/Dialogs.java) is a utility class for displaying well... dialogs. It can display these types of dialog:
* Standard confirmation dialog with OK button.
* Option dialog with buttons like Yes, No, Cancel
* Error dialog with OK button
* Error dialog with OK button, and Details button [Showcase](http://dl.kotcrab.com/github/vis/viserrordialog.gif)
* Input dialog [Screenshot](http://dl.kotcrab.com/github/vis/inputdialog.png)
* Input dialog with validator (see [VisValidableTextField](https://github.com/kotcrab/vis-editor/wiki/VisValidableTextField))

Dialogs has only static methods.

```java
showOKDialog (Stage stage, String title, String text)

//without details
showErrorDialog (Stage stage, String text)

//with stacktrace as details
showErrorDialog (Stage stage, String text, Exception exception)

//with custom details
showErrorDialog (Stage stage, String text, String details)

//option dialog (return OptionDialog because you may want to change buttons text)
OptionDialog showOptionDialog (Stage stage, String title, String text, OptionDialogType type, final OptionDialogListener listener)
```

Input dialog examples:
```java
//input dialog
Dialogs.showInputDialog(getStage(), "enter your name", "name: ", new InputDialogAdapter() {
	@Override
	public void finished (String input) {
		Dialogs.showOKDialog(getStage(), "result", "your name is: " + input);
	}
});

//input dialog that only allows to enter integer
//see IntegerValidator: https://github.com/kotcrab/vis-editor/blob/master/ui/src/test/java/com/kotcrab/vis/ui/test/IntegerValidator.java
Dialogs.showInputDialog(getStage(), "enter int number", null, new IntegerValidator(), new InputDialogAdapter() {
	@Override
	public void finished (String input) {
		Dialogs.showOKDialog(getStage(), "result", "you entered: " + input);
	}
});
```