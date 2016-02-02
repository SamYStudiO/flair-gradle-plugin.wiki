####Flair properties overview with their default value: 
```
flair {
	moduleName "app"
	packageName ""
	autoGenerateVariantDirectories true

	debug false
	generateAtfTexturesFromDrawables false

	appId "${ packageName }"
	appIdSuffix ""
	appName project.name
	appNameSuffix ""
	appFileName "${ appName }${ appNameSuffix }"
	appVersion "1.0.0"
	appFullScreen true
	appAspectRatio "any"
	appAutoOrient true
	appDepthAndStencil false
	appDefaultSupportedLanguages "en"

	compileMainClass //default is target platform dependent
	compileOption ""

	packageTarget null
	packageX86 false
	packageExcludeResources //default is target platform dependent
	packageConnect null
	packageListen null //7936 if debug is true
	packageSampler false
	packageHideAneLibSymbols false
	packagePlatformSdk null

	signingAlias null
	signingKeyPass null
	signingProviderName null
	signingTsa null
	signingStoreType "pkcs12"
	signingKeyStore //default is target platform dependent
	signingProvisioningProfile //default is package target dependent
	signingStorePass //default is target platform dependent

	adlScreenSize "540x920:540x960"
	adlScreenDpi 240
	adlPubId null
	adlNoDebug false
	adlAtLogin false
	adlParameter ""
}
```
####Global properties
* **moduleName**
Name of the root directory containing all project files
* **packageName**
Name of the root package containing as files (for example com.hello.world)
* **autoGenerateVariantDirectories**
if true variant directory is automaticlly added under src folder when you add a new [variant]()

####App descriptor properties
* **appId**, **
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
