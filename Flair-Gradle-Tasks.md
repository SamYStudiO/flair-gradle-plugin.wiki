###Other tasks
![other_tasks](other_tasks.png)

Tasks listed under other group should not be execute manually, theses tasks are dependencies from other tasks.

* **processAppDescriptorXxx**

Merge app descriptor xml from xxx platform/variant with your app Flair properties into corresponding platform/variant folder in your build folder.

* **processAsLibrariesXxx**

Merge actionscript libraries from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processAssetsXxx**

Merge asset folders from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processClassesXxx**

Merge actionscript source classes from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processExtensionsXxx**

Merge air native extensions from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processIconsXxx**

Merge icons from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processLibrariesXxx**

Merge swc libraries from xxx platform/variant into corresponding platform/variant folder in your build folder.

* **processResourcesXxx**

Merge resource folders from xxx platform/variant into corresponding platform/variant folder in your build folder. This task depends on publishAtlasesXxx if you have applied [TexturePacker plugin]().

* **processSplashsXxx**

Merge splash screens from xxx platform/variant into corresponding platform/variant folder in your build folder.

===
###Build tasks
![build_tasks](build_tasks.png)

* **assembleXxx**

Merge all resources from the xxx platform/variant into your build folder. A sub folder is created for each platform/variant into your build folder, for example ios, ios_debug, ios_release, etc... This tasks depends on all processXxx tasks.

* **assemble**

Merge all resources from all platforms/variants into your build folder, each platform/variant got their own sub folder. This task depends on all assembleXxx tasks.

* **compileXxx**

Compile swf into the corresponding platform/variant folder into your build folder. This task depends on processClassesXxx, processAsLibrariesXxx and processLibrariesXxx.

* **clean**

Delete your build folder.

===
###Package tasks
![package_tasks](package_tasks.png)

* **packageXxx**

Package your project into an ipa, apk or native (exe, dmg) application from the xxx platform/variant. This task depends on compileXxx, processAppDescriptorXxx, processResourcesXxx, processAssetsXxx, processIconsXxx and processSplashsXxx.

===
###Install tasks
![install_tasks](install_tasks.png)

* **installXxx**

Install your packaged application from xxx platform/variant to the first connect device. This task depends on packageXxx.

===
###Uninstall tasks
![uninstall_tasks](uninstall_tasks.png)

* **uninstallXxx**

Uninstall your xxx platform/variant from the first connect device.

===
###Launch tasks
![launch_tasks](launch_tasks.png)

* **launchAdlXxx**

Launch your xxx platform/variant using ADL emulator. This task depends on compileXxx ,processAppDescriptorXxx, processResourcesXxx, processAssetsXxx, processIconsXxx and processSplashsXxx.

* **launchDeviceXxx**

Launch your xxx platform/variant from the first connect device. This task depends on installXxx.

===
###Devices tasks
![devices_tasks](devices_tasks.png)

* **listDevicesXxx**

List all connect devices from the xxx platform

===
###Documentation task
![documentation_tasks](documentation_tasks.png)

* **asdoc**

Generate asdoc from your sources class into asdoc folder from your build folder

===
###Texturepacker tasks
![texturepacker_tasks](texturepacker_tasks.png)

Theses tasks are available only if you have applied [TexturePacker plugin]()

* **publishAtlasesXxx**

Generate atlases from your tps files 

