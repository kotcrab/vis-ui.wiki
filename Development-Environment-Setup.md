### Setting up VisEditor development environment

Just import VisUI, VisEditor, VisRuntime projects via Maven integration in your IDE

### Resolving VisEditor and VisRuntime Spine dependency
(not required for now)

1.Clone https://github.com/EsotericSoftware/spine-runtimes repo <br>
2.Import spine-libgdx project to Eclipse (use 'existing Eclipse project') <br>
4.Right-click on project, `Configure` -> `Convert to Maven project`. Set version to `1.0.0`, click Finish. <br>
5.Open pom.xml add dependency (change version to current newest): <br>

```java
<dependencies>
	<dependency>
		<groupId>com.badlogicgames.gdx</groupId>
		<artifactId>gdx</artifactId>
		<version>1.5.4</version>
	</dependency>
</dependencies>
```

6.Execute `mvn install` from terminal<br>
7.Ask yourself why Spine runtime is not in Maven Central Repository