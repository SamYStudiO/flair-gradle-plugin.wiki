Here are all flair gradle properties : 
```
flair {
    moduleName = "app"

    appId = "hello.world" //required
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

* **moduleName**
When generating project (using scaffold task) flair create a new flash module using this property to define module name, once scaffold task has been execute changing this property has no effect.

* **appId**
This property will set your package structure while scaffolding and set air app descritor id. Once scaffold task has been execute you may only change air app descriptor id, changing this property will not change your package structure.

* **appName**, **appFullScreen** , **appAspectRatio**, **appAutoOrient**, **appDepthAndStencil**
These properties will simply update corresponding nodes in your air app descriptor xmls.

* **appVersion**
As previous properties this will set **version** node in your app descriptor xmls, this property can be auto increment using **versioning/incrementVersion** task.

* **defaultLocale**
Flair automatically set **supportedLanguages** node from your air app descriptor xmls by parsing **resources/values-_langue_-_region_** folders, unfortunately flair cannot detect language from default values directory, this property will set this missing language.

* **generateATFTexturesFromAtlases**
This property indicates if you want to auto generate atf textures from your generated atlases using **atlases/generateAtlases** task. Note this will only generate etc2 atf textures and flair will detect automatically if device is compatible otherwise will fallback with png textures. Also note if this property is true, packaged appllication will be larger since it will contain both atf and png file.

* **xxxExcludeResources**
These properties define for each platform which resources to exclude from resources directory. This is really useful with drawable resources since depending on platform you won't need all resource resolutions. For example on iOS you only need xhdpi (x2) and xxhdpi (x3) to cover most of actual devices (if you want to add 1st generation device you may add mdpi (x1)). By default on android ldpi and xxxhdpi are exclude, ldpi are for old devices so we may skip it now on and xxxhdpi is not really used actually, larger actual android devices may still used xxhdpi resources.
