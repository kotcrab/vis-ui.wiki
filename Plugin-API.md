# WORK IN PROGRESS
# Don't try to do anything yet, please

***

VisEditor possibilities can be extended by writing plugins. This article will show you general principles of creating plugins. Note that VisEditor plugin API is not mature and it subject to change in the future, consider contacting me (Kotcrab) before you start doing something super complex.

VisEditor loads plugins from: `app folder/plugins/`. Each plugin has it's own separate folder. Inside that folder there is one jar plugin file. Optionally there may be additional directory there called `lib` where external plugin libraries are stored. Example directory structure:
```
-editor app directory
 |- vis-editor-x.y.z.jar           # main editor jar file
 |- lib                            # internal editor libraries
 \- plugins                        # plugin storage folder
    \- spine                       # plugin folder
      |- spine.jar                 # main plugin jar file
      \- lib                       # additional plugin libraries
        |- spine-runtime.jar       
    \- myplugin                    # some other plugin folder
      \- myplugin.jar
```

As the time of writing this, plugins can't be hot swapped and can't be loaded after VisEditor initialization phase however this might change in the future.

Requirements:
* knowledge of VisRuntime ([javadocs](http://vis.kotcrab.com/docs/runtime/)) and VisEditor public API ([javadocs](http://vis.kotcrab.com/docs/plugin-api/)). 
* Maven must be installed and command `mvn` must be available from terminal.
* Intellij IDEA (not required however this article will only cover setup in IDEA)

#### Plugin Manifest
Plugin jar manifest must contain following entries or it won't be loaded by editor:
```
Plugin-Id: fancy-plugin     # plugin id in lowercase, words separated by dash
Plugin-Name: Fancy Plugin   # human readable name
Plugin-Description: Plugin that does all the fancy things  #short description
Plugin-Provider: Kotcrab    # author name
Plugin-Version: 1.0.0       # plugin version
Plugin-Compatibility: 4     # target editor compatibility, 4 for 0.3.X
```
Tools like Maven or Gradle can be used to automate plugin manifest generation. (see bellow)

### Tools setup
1. VisEditor jar is not available in Maven Central and must be installed manually, [download stable editor](http://dl.kotcrab.com/vis/editor/stable/) version you want to target, navigate to that folder and execute following command to install it to your local repository: `mvn install:install-file -Dfile=vis-editor-x.y.z.jar`
2. Setup your Vis development environment in Intellij IDEA as described in [[Building Vis From Source]] (you only need to do "Project Setup" and "Launching Editor" parts)

### Workflow
Write some plugin code, compile plugin and put it in `editor/plugins/your-plguin-folder`, run editor and test changes, rinse and repeat. 

### Build tools examples

Example Maven POM file for plugin
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <artifactId>fancy-plugin</artifactId>
    <packaging>jar</packaging>
    <version>1.0.0</version>
    <name>Fancy plugin</name>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <build>
        <resources>
            <resource>
                <directory>src</directory>
                <includes>
                    <include>**/*</include>
                </includes>
                <excludes>
                    <exclude>**/*.java</exclude>
                </excludes>
            </resource>
        </resources>

        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.3</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>2.6</version>
                <configuration>
                    <archive>
                        <manifestEntries>
                            <Plugin-Id>${project.artifactId}</Plugin-Id>
                            <Plugin-Name>${project.name}</Plugin-Name>
                            <Plugin-Description>Plugin that does all the fancy things</Plugin-Description>
                            <Plugin-Provider>Kotcrab</Plugin-Provider>
                            <Plugin-Version>${project.version}</Plugin-Version>
                            <Plugin-Compatibility>4</Plugin-Compatibility>
                        </manifestEntries>
                    </archive>
                    <outputDirectory>../../Editor/target/plugins/fancy-plugin</outputDirectory>
                    <finalName>${project.artifactId}</finalName>
                </configuration>
            </plugin>
        </plugins>
    </build>

    <dependencies>
        <dependency>
            <groupId>com.kotcrab.vis</groupId>
            <artifactId>vis-editor</artifactId>
            <version>0.3.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```