####Flair properties overview with their default value: 
```
flair {
  moduleName "app"
  packageName null
  autoGenerateVariantDirectories true

  debug false
  generateAtfTexturesFromDrawables false

  appId "{packageName}"
  appIdSuffix ""
  appName project.name
  appNameSuffix ""
  appFileName "{appName}{appNameSuffix}"
  appVersion "1.0.0"
  appFullScreen true
  appAspectRatio "any"
  appAutoOrient true
  appDepthAndStencil false
  appDefaultSupportedLanguages "en"

  compileMainClass //default is platform dependent
  compileOption // add a compile argument
  compileOptions // add multiple compile arguments

  packageTarget //default is platform dependent
  packageX86 false
  packageExcludeResources //default is platform dependent
  packageConnect null
  packageListen null //7936 if debug is true
  packageSampler false
  packageHideAneLibSymbols false
  packagePlatformSdk null

  signingAlias null
  signingProviderName null
  signingTsa null
  signingKeyPass null
  signingStoreType "pkcs12"
  signingKeyStore //default is platform dependent
  signingStorePass //default is platform dependent
  signingProvisioningProfile //default is package target dependent

  adlScreenSize "540x920:540x960"
  adlScreenDpi 240
  adlPubId null
  adlNoDebug false
  adlAtLogin false
  adlParameter // add a adl argument
  adlParameters // add multiple adl arguments
}
```
===
####Flair properties
Properties used to configure Flair.

* **moduleName**
Name of the root directory containing all project files
* **packageName**
Name of the root package containing actionscript files (for example com.hello.world)
* **autoGenerateVariantDirectories**
if true a variant directory is automatically added under src folder when you add a new [variant]()

===
####App descriptor properties
Theses properties will be written in your app descriptor files when using assembleXxx tasks from **build** group.

* **appId**, **appName**, **appFileName**, **appVersion**, **appFullScreen**, **appAspectRatio**, **appAutoOrient**, **appDepthAndStencil**
These properties will be written in their equivalent from app descriptor.
* **appIdSuffix** Add a suffix to current app id this may be useful when using different [variants]()
* **appNameSuffix** Add a suffix to current app name this may be useful when using different [variants]()
* **appDefaultSupportedLanguages** this is the default language to add in supportedLanguages node from your app descriptor xml, only set your default language since others languages will be automatically detected from your resources

===
####Compile properties
Properties to configure compilation when using compileXxx tasks from **build** group.

* **compileMainClass** Compilation main class, default is "{packageName}.MainIos" for IOS platform, "{packageName}.MainAndroid" for Android platform and "{packageName}.MainDesktop" for Desktop platform
* **compileOption** , **compileOptions** Additional options you may want to add to compiler, for example:
```
compileOption "-swf-version=30"
compileOptions "-swf-version=30" , "-define+=CONFIG::HELLO,world"
```
Check [Adobe documentation](http://help.adobe.com/fr_FR/flex/using/WS2db454920e96a9e51e63e3d11c0bf69084-7a92.html) for compiler options.

===
####Package properties
Properties to configure packaging when using tasks from **package** group.

* **packageExcludeResources**
* **packageTarget** If you don't set package target default will be as following:
  * Ios: *ipa-debug* if debug is true else *ipa-test*
  * Android: *apk-debug* if debug is true else *apk-captive-runtime*
  * Desktop: *native* as this is the only supported target for Desktop platform
* **packageX86**
* **packageConnect**
* **packageListen**
* **packageSampler**
* **packageHideAneLibSymbols**
* **packagePlatformSdk**

Check [Adobe documentation](http://help.adobe.com/en_US/air/build/WS901d38e593cd1bac1e63e3d128cdca935b-8000.html) for packaging options.

===
####Signing properties
Properties to configure signing when packaging.

* **signingProvisioningProfile** default values are set as following:
  * target **ipa-app-store**: src/ios/signing/store/profile.mobileprovision
  * target **ipa-ad-hoc**: src/ios/signing/adhoc/profile.mobileprovision
  * any **other target**: src/ios/signing/development/profile.mobileprovision
* **signingKeyStore** default values are set as following:
  * **Ios**
    * target **ipa-app-store**: src/ios/signing/store/certificate.p12
    * target **ipa-ad-hoc**: src/ios/signing/adhoc/certificate.p12
    * any **other target**: src/ios/signing/development/certificate.p12
  * **Android**: src/android/signing/certificate.p12
  * **Desktop**: src/desktop/signing/certificate.p12
* **signingStorePass** default values are set as following:
  * **Ios**
    * target **ipa-app-store**: content from src/ios/signing/store/password.txt
    * target **ipa-ad-hoc**: content from src/ios/signing/adhoc/password.txt
    * any **other target**: content from src/ios/signing/development/password.txt
  * **Android**: content from src/android/signing/password.txt
  * **Desktop**: content from src/desktop/signing/password.txt
* **signingAlias**
* **signingProviderName**
* **signingTsa**
* **signingKeyPass**
* **signingStoreType**

Check [Adobe documentation](http://help.adobe.com/en_US/air/build/WS5b3ccc516d4fbf351e63e3d118666ade46-7f72.html) for signing options.

===
####ADL properties
Properties to configure ADL emulator when using tasks from **launch** group.

* **adlScreenSize** Adl emulator screen size
* **adlScreenDpi** Adl emulator screen dpi (undocumented from Adobe documentation)
* **adlPubId**
* **adlNoDebug**
* **adlAtLogin**
* **adlParameter**, **adlParameters**

Check [Adobe documentation](http://help.adobe.com/en_US/air/build/WSfffb011ac560372f-6fa6d7e0128cca93d31-8000.html) for adl options.