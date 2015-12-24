From IntelliJ IDEA create a new gradle project.
Once project is initialized replace gradle.build content with this template :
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