From IntelliJ IDEA create a new gradle project.
Once project is initialized replace gradle.build content with this template containing all flair properties :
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
Edit appId property, this will edit air app xml with it and create a scaffold with corresponding directories. Once appId is defined you can run gradle generateProject task from scaffold group. This will create all files and directories you need to start working on your project.
One last thing you need to edit is local.properties file that has just beed created from scaffold task, you need to specify you Adobe AIR sdk root directory.

If you already set this sdk in your IntelliJ environnement you are good to go and may run/debug android_dev_hdpi_540x960 configuration to check everything is ok.