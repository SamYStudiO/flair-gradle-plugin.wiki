TexturePacker plugin make easier working with atlases for [TexturePacker](https://www.codeandweb.com/texturepacker) users. If you are using TexturePacker you should definitely add this plugin in your build.gradle.
```
...
apply plugin: "flair.texturepacker"
...
```
___
######WARNING
In order to work [command line tool](https://www.codeandweb.com/texturepacker/documentation#install-command-line) from TexturePacker need to be installed

___
This will add tasks to publish your atlas (.tps) files under texturepacker group, though you may not run these tasks manually since they will be added as dependencies from tasks you may use (compile, package, etc...).
This will also create a tps file under src/main/atlases.

![atlases](images/atlases.png)

This file is already configured to publish your atlas in resources folder, so you may just start drag&dropping images in the corresponding atlases/main folder and compile your app (without having to run TexturePacker program).

You may create as much tps file you need they'll be all process when compiling. Platform and variant folders support this as well , this means you may create atlases folder in your src/{platform/variant}/ folder, theses atlases will be process only for the corresponding platform/variant.
