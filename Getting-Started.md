* From IntelliJ IDEA create a new gradle project.
* Flair plugin can be donwload from gradle, jcenter or maven repositories, once project is initialized replace gradle.build content with one of these to apply flair plugin :
  * **Gradle** < 2.1
  ```
  buildscript {
    repositories {
      maven {
        url "https://plugins.gradle.org/m2/"
      }
    }
    dependencies {
      classpath "gradle.plugin.com.github.samystudio.flair:flair-gradle-plugin:0.5.3"
    }
  }

  apply plugin: "com.github.samystudio.flair"
  ```
  * **Gradle** >= 2.1
  ```
  plugins {
    id "com.github.samystudio.flair" version "0.5.3"
  }
  ```
  * **JCenter**
  ```
  buildscript {
    repositories {
      jcenter()
    }
    dependencies {
      classpath "com.github.samystudio.flair:flair-gradle-plugin:0.5.3"
    }
  }

  apply plugin: "com.github.samystudio.flair"
  ```
  * **Maven**
  ```
  buildscript {
    repositories {
      mavenCentral()
    }
    dependencies {
      classpath "com.github.samystudio.flair:flair-gradle-plugin:0.5.3"
    }
  }

  apply plugin: "com.github.samystudio.flair"
  ```
* Then you may add flair properties to your build.gradle
```
flair {
    moduleName = "app"

    appId = "" //required
    appName = "" // if empty project name is used
    appVersion = "0.0.0"
    appFullScreen = true
    appAspectRatio = "any" // any,portrait,landscape
    appAutoOrient = true
    appDepthAndStencil = false // true if starling masks are required

    defaultLocale = "en"

    generateATFTexturesFromAtlases = true

    iosExcludeResources = "drawable*-ldpi*/**,drawable*-mdpi*/**,drawable*-hdpi*/**,drawable*-xxxhdpi*/**"
    androidExcludeResources = "drawable*-ldpi*/**,drawable*-xxxhdpi*/**"
    desktopExcludeResources = "drawable*-ldpi*/**,drawable*-hdpi*/**,drawable*-xxhdpi*/**,drawable*-xxxhdpi*/**"
}
```
* From flair properties you need to at least edit **appId** property, this will set your app id from all AIR application descriptor xmls and create your scaffold with corresponding directories. You can learn more about flair properties in [Flair Gradle Properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties) page.
* Run gradle **scaffold/generateProject** task, this will create all files and directories you need to start working on your project.
* After scaffolding you need to initialize flash module, go to **File** -> **New** -> **Module from Existing sources...** and then browse to your projet flash module name (by default **app**) and select iml file (by default **app.iml**).
* After module is initialized edit newly created file **local.properties** with your Adobe AIR SDK root path.
* If you already set this SDK in your IntelliJ environment you are good to go, otherwise you need to add your sdk from **File** -> **Project Structure...**.
* To check everything is ok you may run a configuration created from scaffolding, you can try for example tu run/debug **android_emulator_dev_540_960_hdpi.xml**, this will launch app in adl emulator. If you get an error with generateAtlases task while running configuration check you have [**TexturePacker**](https://www.codeandweb.com/texturepacker) installed and its [**command line tool**](https://www.codeandweb.com/texturepacker/documentation) as well. If you don't have a TexturePacker license or don't want to use it check [Disable TexturePacker](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Disable-TexturePacker) page.
* Enjoy!