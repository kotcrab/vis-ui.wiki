# WORK IN PROGRESS

***

VisEditor possibilities can be extended by writing plugins. This article will show you general principles of creating plugins. Note that VisEditor plugin API is not mature and it subject to change in the future, consider contacting me (Kotcrab) before you start doing something super complex.

VisEditor loads plugins from: `app folder/plugins/`. Each plugin has it's own separate folder. Inside that folder there is one jar plugin file with valid plugin manifest. Optionally there may be additional directory there called `lib` where external plugin libraries are stored. Example:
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

Writing plugins required knowledge of VisRuntime ([javadocs](http://vis.kotcrab.com/docs/runtime/)) and VisEditor public API ([javadocs](http://vis.kotcrab.com/docs/plugin-api/))

#### Plugin Manifest
Plugin manifest must contain following entries or it won't be loaded by editor:
```
Plugin-Id: fancy-plugin
Plugin-Name: Fancy Plugin
Plugin-Description: Plugin that does all the fancy things
Plugin-Provider: Kotcrab
Plugin-Version: 1.0.0
Plugin-Compatibility: 4
```
Tools like Maven or Gradle can be used to automate plugin manifest generation. (see bellow)