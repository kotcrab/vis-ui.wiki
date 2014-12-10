VisUI provides a file chooser widget. [Screenshot](http://dl.kotcrab.pl/github/vis/filechooser.png)

Chooser provides quick access to user home and desktop directory, quick access to drives partitions. User can add custom favorites that will appear bellow partitions list.

File chooser should be created once and reused, if you reuse it will load much faster and it will remember last directory that user browsed.

## Simple example

```java

//chooser creation
fileChooser = new FileChooser(Mode.OPEN);
fileChooser.setSelectionMode(SelectionMode.DIRECTORIES);
fileChooser.setListener(new FileChooserAdapter() {
	@Override
	public void selected (FileHandle file) {
		textField.setText(file.file().getAbsolutePath());
	}
});

//button listener
selectFileButton.addListener(new ChangeListener() {
	@Override
	public void changed (ChangeEvent event, Actor actor) {
		//displaying chooser with fade in animation
		getStage().addActor(fileChooser.fadeIn());
	}
});
```