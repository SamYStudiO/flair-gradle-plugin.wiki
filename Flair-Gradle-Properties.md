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

	compileMainClass //default is platform dependent
	compileOption ""

	packageTarget null
	packageX86 false
	packageExcludeResources //default is platform dependent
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
	signingKeyStore //default is platform dependent
	signingProvisioningProfile //default is package target dependent
	signingStorePass //default is platform dependent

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
Name of the root package containing actionscript files (for example com.hello.world)
* **autoGenerateVariantDirectories**
if true a variant directory is automaticlly added under src folder when you add a new [variant]()

####App descriptor properties
* **appId**, **appName**, **appFileName**, **appVersion**, **appFullScreen**, **appAspectRatio**, **appAspectRatio**, **appAutoOrient**, **appDepthAndStencil**
These properties will be written in their equivalent from app descriptor.
* **appIdSuffix** Add a suffix to current app id this may be useful when using different [variants]()
* **appNameSuffix** Add a suffix to current app name this may be useful when using different [variants]()
* **appDefaultSupportedLanguages** this is the default language to add in supportedLanguages node from your app descriptor xml, only set your default language since others languages will be automatically detected from your resources
