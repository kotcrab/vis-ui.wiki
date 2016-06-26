[Table builders](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/building/TableBuilder.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/building/TableBuilder.java) allows to create complex tables using one table and without need to deal with colspan.

![](http://dl.kotcrab.com/github/vis/builders.png)

Depending on table builder implementation, output table can be constructed in different way, pre made implementations are:
* StandardTableBuilder
* CenteredTableBuilder
* GridTableBuilder
* OneRowTableBuilder
* OneColumnTableBuilder

Because that part of code wasn't written by me (Kotcrab), it is very good documented, so I'm sure you will manage ;)

[Example usage](https://github.com/kotcrab/vis-editor/blob/master/ui/src/test/java/com/kotcrab/vis/ui/test/manual/TestBuilders.java)