Flair is a [gradle](http://gradle.org/) plugin that help you build **Adobe AIR projects** (ios, android and desktop). Flair comes up with all tasks you may already use with Ant (compile, install, launch, etc...) but also with all files you need to start working on your projects. Last but not least Flair greatly **improves resource management** using an [Android like](http://developer.android.com/guide/topics/resources/providing-resources.html) approach.

#####FEATURES :
* Comes up with latest stable version of **[Starling](https://github.com/Gamua/Starling-Framework)** and **[Feathers](https://github.com/BowlerHatLLC/feathers)** (as actionscript libraries).
* Almost transparent Flair actionscript library to **manage your resources**.
* Once you're set up you'll be able to compile/test a **template project**.
* **[TexturePacker](https://www.codeandweb.com/texturepacker) plugin** to auto generate your atlases when compiling.
* **[IntelliJ IDEA](https://www.jetbrains.com/idea/) plugin** to allow using standard run/debug configurations from IDEA.
* And more ([**Flair logger**](https://github.com/SamYStudiO/flair-logger), **asdoc** generation , **R class** auto generated resource class as Android, ...).

___
#####INSTALLATION
* [Getting Started](Getting-started)
* [Typical build.gradle](Typical-build-script)

#####SCAFFOLD (PROJECT STRUCTURE)
* [Overview](Scaffold-overview)
* [Project template](Scaffold-template)
* [Application signing](Scaffold-application-signing)

#####GRADLE
* [Tasks](Gradle-tasks)
* [Properties](Gradle-properties)
* [Platform variants](Gradle-platform-variants)
* [Build type variants](Gradle-build-type-variants)
* [Product flavor variants](Gradle-product-flavor-variants)
* [Variant folders](Gradle-variant-folders)
* [Dependencies](Gradle-dependencies) (Add your own sources, libraries, assets, etc... using different folders than default ones) 

#####RESOURCE MANAGEMENT (FLAIR ACTIONSCRIPT LIBRARY)
* [Overview](Resource-management-overview)
* [Resource Screen](Resource-screen-classes)
* [Utils from Flair library](Utils-from-Flair-library)

#####ADDITIONAL PLUGINS
* [TexturePacker plugin](TexturePacker-plugin)
* [IDEA plugin](IDEA-plugin)

#####EXAMPLES
* [Create a testflight build type for iOS](Examples-testflight)
* [Use different Distriqt (native extensions provider) keys for debug and production releases](Examples-distriqt)
* [Package some native extensions with Android only](Examples-android-ane)

#####SUPPORT
* [Wiki](https://github.com/SamYStudiO/flair-gradle-plugin/wiki)
* [Report issue](https://github.com/SamYStudiO/flair-gradle-plugin/issues)
* [Feature request](https://github.com/SamYStudiO/flair-gradle-plugin/issues)
