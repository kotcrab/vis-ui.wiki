*This article applies to VisUI 1.0.0*

[ListView](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/ListView.html) [(source)](https://github.com/kotcrab/VisEditor/blob/master/UI/src/com/kotcrab/vis/ui/widget/ListView.java) allows to create advanced lists. ListView is powerful and flexible, items views are created using list adapter which allows to huge view customization. List item selection can be enabled, it allows to both single and multiple selection mode. List is scrollable, you can specify custom table header and footer. Items can be sorted using supplied comparator.

![](http://dl.kotcrab.com/github/vis/listview.png)

## Creating ListView

```java
SimpleListAdapater<Model> adapter = new SimpleListAdapter<Model>(array);
ListView<Model> view = new ListView<Model>(adapter);
table.add(view.getMainTable()).grow();
```

Creating `ListView` requires to pass instance of `ListAdapter` which is responsible for creating views to array items. In this case we pass `SimpleListAdapter` instance which uses `toString()` to create item view. Adapters also provide methods to manipulate collection elements such as add, remove etc. Those methods should always be used when manipulating collection displayed by ListView because they will automatically update `ListView`. If array was modified directly `adapter.itemsChanged()` must be called before user interacts with `ListView`.

## ItemClickListener
If you want to get notified when user has clicked an view you can set `ItemClickListener` for ListView:
```java
listView.setItemClickListener(new ItemClickListener<Model>() {
	@Override
	public void clicked (Model item) {
		System.out.println("Clicked: " + item.name);
	}
});
```

# TODO

## Creating custom adapter

## Items selection

## View header and footer

## View UpdatePolicy
