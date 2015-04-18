### Setting up VisEditor development environment

Just import VisParent projects via Maven integration in your IDE. It should automatically import dependant project: VisUI, VisRuntime, VisEditor and 2 plugins: Spine and SpineRuntime. If that won't happen just import project one by one.

### Launching VisEditor from command line via Maven
VisEditor uses Maven as it's build system. If you want to run editor without IDE you will have to install Maven 3.2.2 or newer. Command `mvn` must be available from command line. Start by cloning repository or by downloading zip file.

Launching first time:
```
E:\SomeFolder\VisEditor> mvn package -Peditor-plugin-jar
*launch jar created in VisEditor\Editor\target\vis-editor-x.y.z-SNAPSHOT.jar*
```

Launching if nothing outside Editor folder was modified: (Editor source can be modified between launches but if you change something in runtime, ui or plugins you will execute same commands as during first launch)
```
E:\SomeFolder\VisEditor\Editor> mvn pakcage
*launch jar created  in VisEditor\Editor\target\vis-editor-x.y.z-SNAPSHOT.jar*
```
