DialogUtils is a utility class for displaying well... dialogs. It can display three types of dialog:
* Standard confirmation dialog with OK button.
* Error dialog with OK button.
* Error dialog with OK button, and Details button. [Showcase](http://dl.kotcrab.pl/github/vis/viserrordialog.gif)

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