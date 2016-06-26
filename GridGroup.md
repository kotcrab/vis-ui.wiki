[`GridGroup`](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/layout/GridGroup.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/layout/GridGroup.java) is as widget group that arranges multiple widgets into grid. Item size and spacing can be specified in constructors. `GridGroup` is available since VisUI 0.7.2

[[images/ui/gridgroup.png | width=350px]]

```java
GridGroup group = new GridGroup(64, 4); //item size 64px, spacing 4px
group.addActor(actor1)
group.addActor(actor2)
//...
```

Grid group can be embedded in scroll pane. However in such case scrolling in X direction must be disabled.

```java
VisScrollPane scrollPane = new VisScrollPane(group);
scrollPane.setScrollingDisabled(true, false); //disable X scrolling
```