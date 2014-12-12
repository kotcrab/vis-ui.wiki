VisUI provides a file chooser widget. [Screenshot](http://dl.kotcrab.pl/github/vis/filechooser.png)

Chooser provides quick access to user home and desktop directory, quick access to drives partitions. User can add custom favorites that will appear bellow partitions list. Chooser is OS dependent and can be only used on desktop platform.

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

## Favorites storage
Favorites are persistent so they have to be saved to a preferences file. If not changed file chooser will use default that may cause sharing favorites with other applications using VisUI. To avoid that call:
```java
FileChooser.setFavoritesPrefsName(String name)
```
Where name is your program package for example: com.seriouscompay.seriousprogram

## Mode
When creating file chooser you must pass mode that it will use, there are two possibilities **Mode.SAVE** and **Mode.OPEN**. It changes chooser texts and behavior, it also displays overwrite warring messages when dialog is in **SAVE** mode.

## Selection mode
The following selection modes are available: **FILES, DIRECTORIES, FILES_AND_DIRECTORIES**. Please note that if dialog is in DIRECTORIES mode files still will be displayed, if user tries to select file, error message will be showed. Default is **SelectionMode.FILES**.

## Current directory
Default folder that will chooser display after creation is user home directory, this can be changed by calling:
```java
chooser.setDirectory(String)

chooser.setDirectory(File)

chooser.setDirectory(FileHandle)
```

String path will be tried to resolved using absolute FileHandle. Same for passing File (**dir.getAbsolutePath()** is called)

## Locale
All chooser text can be changed by creating locale object ([FileChooserLocale](https://github.com/kotcrab/VisEditor/blob/master/UI/src/pl/kotcrab/vis/ui/widget/file/FileChooserLocale.java)). Please note that Locale object must be passed during chooser creation and cannot be changed later. When not passed chooser is using default one.

## Multiple selection
Chooser allow to select mutiple files. It is disabled by default, to enable it call:
```java
chooser.setMultiselectionEnabled(true)
```

To select multiple files you need to press a key on keyboard, default is **Keys.CONTROL_LEFT**, to change it call:
```java
chooser.setMultiselectKey (int multiselectKey)
```
Where **multiselectKey** value comes from LibGdx **Keys** class.

## Listener
## Filter
