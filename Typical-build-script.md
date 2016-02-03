Here is a typical build.gradle file you may want to copy/paste to get started.
To make it works you'll need to uncomment at least one platform support and edit packageName and appId properties.
```
buildscript {
    repositories {
        jcenter( )
    }

    dependencies {
        classpath "com.github.samystudio.flair:flair-gradle-plugin:0.7.0"
    }
}

//apply plugin: "flair.ios" // uncomment to add iOS support
//apply plugin: "flair.android" // uncomment to add Android support
//apply plugin: "flair.desktop" // uncomment to add Desktop support
//apply plugin: "flair.texturepacker" // uncomment to add TexturePacker support
//apply plugin: "flair.idea" // uncomment to add IDEA support

flair {
  packageName "" // set your package name here (for example com.hello.world)
	
  appId "" // set your application id here
  appName null // set your app name here or leave null if you want to use your project name
  appVersion "1.0.0"
  appFullScreen true
  appAspectRatio "any" //any, portrait or landscape
  appAutoOrient true
  appDepthAndStencil false // true if Starling masks are used
  appDefaultSupportedLanguages "en"
  
  buildTypes {
    debug {
      debug true
    }
    release {
      
    }
  }
  
  // uncomment if you are targeting iOS
  /*ios {
    buildTypes {
      release {
        packageTarget "ipa-app-store" // this is required since default is ipa-test when debug is false
      }
    }
  }*/
  
  // uncomment if you are targeting armv7 and x86 platform from android
  /*android {
     productFlavors {
      armv7 {
        
      }
      x86 {
        packageX86 true
      }
    }
  }*/
}
```