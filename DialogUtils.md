DialogUtils is a utility class for displaying well... dialogs. It can display three types of dialog:
* Standard confirmation dialog with OK button.
* Error dialog with OK button.
* Error dialog with OK button, and Details button. [Showcase](http://dl.kotcrab.pl/github/vis/viserrordialog.gif)
* Input dialog [Screenshot](http://dl.kotcrab.pl/github/vis/inputdialog.png)
* Input dialog with validator (see [VisValidableTextField](https://github.com/kotcrab/VisEditor/wiki/VisValidableTextField))

DialogUtils has only static methods.

```java
showOKDialog (Stage stage, String title, String text)

//without details
showErrorDialog (Stage stage, String text)

//with stacktrace as details
showErrorDialog (Stage stage, String text, Exception exception)

//with custom details
showErrorDialog (Stage stage, String text, String details)
```

Input dialog examples:
```java
//input dialog
DialogUtils.showInputDialog(getStage(), "enter your name", "name: ", new InputDialogAdapter() {
	@Override
	public void finished (String input) {
		DialogUtils.showOKDialog(getStage(), "result", "your name is: " + input);
	}
});

//input dialog that only allows to enter integer
//see IntegerValidator: https://github.com/kotcrab/VisEditor/blob/master/UI/test/com/kotcrab/vis/ui/test/IntegerValidator.java
DialogUtils.showInputDialog(getStage(), "enter int number", null, new IntegerValidator(), new InputDialogAdapter() {
	@Override
	public void finished (String input) {
		DialogUtils.showOKDialog(getStage(), "result", "you entered: " + input);
	}
});
```