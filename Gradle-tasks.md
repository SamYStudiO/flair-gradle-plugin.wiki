Here is a listing from all Flair gradle tasks. Note tasks may depend on each other and "incremental task" is on, this means tasks will be executed only if required.
Most tasks are platform/variant dependent, when they need to write into your build folder a sub folder is created for each platform/variant, for example build/ios, build/ios_debug, build/ios_release, etc... 

###Other tasks
![other_tasks](images/other_tasks.png)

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

Merge resource folders from xxx platform/variant into corresponding platform/variant folder in your build folder. This task depends on publishAtlasesXxx if you have applied [TexturePacker plugin](TexturePacker-plugin).

* **processSplashsXxx**

Merge splash screens from xxx platform/variant into corresponding platform/variant folder in your build folder.

===
###Build tasks
![build_tasks](images/build_tasks.png)

* **assembleXxx**

Merge all resources from the xxx platform/variant in your build folder. This tasks depends on all processXxx tasks.

* **assemble**

Merge all resources from all platforms/variants in your build folder, each platform/variant got their own sub folder. This task depends on all assembleXxx tasks.

* **compileXxx**

Compile swf into the corresponding platform/variant folder in your build folder. This task depends on processClassesXxx, processAsLibrariesXxx and processLibrariesXxx.

* **clean**

Delete your build folder.

===
###Package tasks
![package_tasks](images/package_tasks.png)

* **packageXxx**

Package your project into an ipa, apk or native (exe, dmg) application from the xxx platform/variant. This task depends on compileXxx, processAppDescriptorXxx, processResourcesXxx, processAssetsXxx, processIconsXxx and processSplashsXxx.

===
###Install tasks
![install_tasks](images/install_tasks.png)

* **installXxx**

Install your packaged application from xxx platform/variant to the first connected device. This task depends on packageXxx.

===
###Uninstall tasks
![uninstall_tasks](images/uninstall_tasks.png)

* **uninstallXxx**

Uninstall your xxx platform/variant from the first connected device.

===
###Launch tasks
![launch_tasks](images/launch_tasks.png)

* **launchAdlXxx**

Launch your xxx platform/variant using ADL emulator. This task depends on compileXxx ,processAppDescriptorXxx, processResourcesXxx, processAssetsXxx, processIconsXxx and processSplashsXxx.
If your are launching a debug version and want to debug it you need to run a remote debugger first.

___
######IntelliJ users
To run a remote debugger from IntelliJ, edit your run/debug configurations and add a remote debugger as the image below.
![remote_debugger](images/remote_debugger.png)
Each time you want to debug your application using launchAdlXxx task, run this remote debugger configuration first.
Note using [IDEA plugin](IDEA-plugin) will automatically create run/debug configurations for each platform/variant so you may consider using them insteadof launchAdlXxx task since you won't have to run this remote debugger.

___

* **launchDeviceXxx**

Launch your xxx platform/variant to the first connected device. This task depends on installXxx.

===
###Devices tasks
![devices_tasks](images/devices_tasks.png)

* **listDevicesXxx**

List all connect devices from the xxx platform.

===
###Documentation task
![documentation_tasks](images/documentation_tasks.png)

* **asdoc**

Generate asdoc from your sources class into asdoc folder in your build folder.

===
###Texturepacker tasks
![texturepacker_tasks](images/texturepacker_tasks.png)

These tasks are available only if you have applied [TexturePacker plugin](IDEA-plugin).
In most cases you won't execute these tasks manually since they are dependencies from other tasks

* **publishAtlasesXxx**

Generate atlases from your tps files.

