[CollapsibleWidget](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/CollapsibleWidget.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/CollapsibleWidget.java) is a widget containing table that can be collapsed. [Showcase](http://dl.kotcrab.com/github/vis/collapsiblewidget.gif)

Example usage:
```java
VisTable table = new VisTable();
collapsibleWidget = new CollapsibleWidget(table);

collapseButton.addListener(new ChangeListener() {
	@Override
	public void changed (ChangeEvent event, Actor actor) {
		collapsibleWidget.setCollapsed(!collapsibleWidget.isCollapsed());
	}
});
```

[Another example (from demo gif)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/test/java/com/kotcrab/vis/ui/test/manual/TestCollapsible.java)