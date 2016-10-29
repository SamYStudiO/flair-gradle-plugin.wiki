Here is a typical build.gradle file you may want to copy/paste to get started.
To make it works you'll need to uncomment at least one platform support and edit packageName.
```
buildscript {
  repositories {
    jcenter( )
  }

  dependencies {
    classpath "com.github.samystudio.flair:flair-gradle-plugin:0.8.0"
  }
}

//apply plugin: "flair.ios" // uncomment to add iOS support
//apply plugin: "flair.android" // uncomment to add Android support
//apply plugin: "flair.desktop" // uncomment to add Desktop support
//apply plugin: "flair.texturepacker" // uncomment to add TexturePacker support
//apply plugin: "flair.idea" // uncomment to add IDEA support
//apply plugin: "flair.fdt" // uncomment to add FDT support

flair {
  packageName "" // set your package name here (for example com.hello.world)
	
  appId null // set your application id here, if null packageName is used
  appName null // set your app name here or leave null if you want to use your project name
  appVersionLabel "1.0.0"
  appVersionNumber "1"
  appFullScreen true
  appAspectRatio "any" //any, portrait or landscape
  appAutoOrients true
  appDepthAndStencil false // true if Starling masks are used
  appDefaultSupportedLanguage "en" // valid languages are en, de, es, fr, it, ja, ko, pt, ru, cs, nl, pl, sv, tr, zh
  
  buildTypes {
    debug {
      debug true
    }
    release {
      
    }
  }
  
  // uncomment if you are targeting iOS
  /*ios {
  
    // uncomment if you're targeting handsets only
    // packageExcludeDrawables "ldpi" , "mdpi" , "hdpi" , "xxxhdpi"
    
    // uncomment if you're targeting tablets only
    // packageExcludeDrawables "ldpi" , "hdpi" , "xxhdpi" , "xxxhdpi"
    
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