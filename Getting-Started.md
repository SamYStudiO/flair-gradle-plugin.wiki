#Getting Started

1. From IntelliJ IDEA create a new gradle project.
2. Once project is initialized replace gradle.build content with this template containing all flair properties :
```
    buildscript {
        repositories {
            maven {
                url uri( "http://projects.samystudio.net/repo/" )
            }
            mavenCentral( )
        }
        dependencies {
            classpath group: "com.flair" , name: "flair" , version: "0.5.2"
        }
    }
    
    apply plugin: "flair"
    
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
3. From flair properties you need to at least edit appId property, this will set your app id from all air application descriptor xmls and create your scaffold with corresponding directories. You can learn more from flair properties in [Flair Gradle Properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties) page.
4. Run gradle generateProject task from scaffold group. This will create all files and directories you need to start working on your project.
5. After scaffolding edit newly created file local.properties with your Adobe AIR SDK root path.
6. If you already set this SDK in your IntelliJ environment you are good to go, otherwise you need to add your sdk from **File** -> **Project Structure...**.
7. To check everything is ok you may run a configuration created from scaffolding, you can try for example tu run/debug **android_dev_540_960_hdpi.xml**, this will launch app in adl emulator.
8. Enjoy!