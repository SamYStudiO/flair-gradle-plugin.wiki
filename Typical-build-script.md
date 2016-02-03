Here is a typical build.gradle file you may want to copy/paste to get started
```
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
  
  buildType {
  
    debug {
      debug true
    }
    
    release {
    
    }
  }
  
  // only if you are targeting ios
  ios {
    buildType {
    
      release {
        packageTarget "ipa-app-store" // this is required since default is ipa-test when debug is false
      }
    }
  }
}
```