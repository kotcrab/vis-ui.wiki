TabbedPane is a well... tabbed pane like you can see in your browser or almost any text editor. TabbedPane is available since VisUI 0.7.0

![](http://dl.kotcrab.com/github/vis/tabbedpane.png)

Except boring features like adding, removing, inserting tabs you can do: marking tab as dirty so when user will try to close it, pane will automatically display “Do you want to save changes?” dialog. You can make a tab which user won’t be able to close. You can also allow user deselect tab, allowing that there won't be any active tab.

### Displaying tab content
TabbedPane doesn't manage displaying tab content for you, you have to do it manually. This approach gives more flexibility. TabbedPane#getTable() returns ONLY table for tab switcher:
![](http://dl.kotcrab.com/github/vis/tabswitcher.png)

To display current content tab you have to add listener to TabbedPane and when tab was switched you have to get tab content table (tab.getContentTable()) and add it to some other table what will display tab view.

Example:
```java
tabbedPane.addListener(new TabbedPaneAdapter(){
    @Override
    public void switchedTab (Tab tab) {
        Table content = tab.getContentTable();

        someOtherTable.clearChildren();
        someOtherTable.add(content).expand().fill();
    }
});
```
