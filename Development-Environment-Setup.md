### Setting up VisEditor development environment

Just import VisParent project via Maven integration in your IDE (pom.xml in root repository directory). Your IDE should automatically import dependent project: VisUI, VisRuntime, VisEditor and 2 plugins: Spine and SpineRuntime. If that won't happen just import projects one by one.

### Launching VisEditor from command line via Maven
VisEditor uses Maven for its build system. If you want to run editor without IDE you will have to install Maven. Command `mvn` must be available from command line. 

Start by cloning repository or by downloading zip file.

Launching first time:
```
E:\SomeFolder\VisEditor> mvn package -Peditor-plugin-jar
E:\SomeFolder\VisEditor> cd Editor
E:\SomeFolder\VisEditor\Editor> mvn exec:java
```
First launch will take more time, Maven will have to download all required dependencies.

Launching if nothing outside editor folder was modified: (editor source can be modified between launches but if you change something in runtime, ui or plugins you will execute same commands as during first launch)
```
E:\SomeFolder\VisEditor\Editor> mvn exec:java
```
