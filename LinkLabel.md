[LinkLabel](http://kotcrab.com:8080/job/visui/javadoc/com/kotcrab/vis/ui/widget/LinkLabel.html) [(source)](https://github.com/kotcrab/vis-editor/blob/master/ui/src/main/java/com/kotcrab/vis/ui/widget/LinkLabel.java) allows to create label with clickable link. Links can have custom text. By default clicking link will open it in default browser, this can be changed by settings label listener. `LinkLabel` was added in VisUI 0.7.2.

```java
//LinkLabel with no custom text, will be just displayed as link
new LinkLabel("https://github.com/kotcrab/viseditor")).row(); 

//LinkLabel with custom text
new LinkLabel("kotcrab blog", "http://kotcrab.com")).row();
```

If you want to do something else than opening browser after clicking on label, you can set custom listener:
```java
linkLabel.setListener(new LinkLabelListener() {
	@Override
	public void clicked (String url) {
		//do something here
	}
});
```