USL (UI Styling Language) is an alternative for writing skin styles in JSON file for `scene2d.ui`.

USL syntax is very similar to JSON but it allows extending and inheriting other styles which results in much cleaner skin file. Take a look at [VisUI style](https://github.com/kotcrab/VisEditor/blob/master/USL/src/com/kotcrab/vis/usl/visui-0.7.7.usl) written in USL, the same skin [in JSON](https://github.com/kotcrab/VisEditor/blob/master/UI/src/com/kotcrab/vis/ui/uiskin.json)

USL files are converted to JSON by `vis-usl.jar`