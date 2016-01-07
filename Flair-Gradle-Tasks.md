* **atlases/generateAtlases**

This task publishes all your [TexturePacker](https://www.codeandweb.com/texturepacker) atlases (.tps) found in your src/main directory. If you set **generateATFTexturesFromAtlases** to true from your [flair gradle properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties), this will also generates atf textures from those atlases.

* **generated/generateFontClass**

This task generates Fonts class in src/main/generated. Font class embeds all fonts found in src/main/fonts directory. You need to add **Bold**/**Italic**/**Cff**" explicitly in your font file name (for example arialBold.ttf, arialBoldItalicCff.ttf, verdanaCff.ttf), for better readability and class property name generation use camelCase with your font file names.

* **generated/autoGenerateFontClass**

Same as previous task but will also run a daemon to listen for changes in src/main/fonts directory to automaticaly generate Font class

* **generated/generateResourceClass**

This task generates R class in src/main/generated. R class works the same way android R class but will give you a typed reference to all resources instead of an id.

* **generated/autoGenerateResourceClass**

Same as previous task but will also run a daemon to listen for changes in src/main/resources directory to automaticaly generate R class

* **process resources/processAndroidResources**

Copy all resources required for android (from src/main/resources, src/main/assets, src/main/android/splashs, src/main/android/icons into build dir). 

* **process resources/processDesktopResources**

Copy all resources required for desktop (from src/main/resources, src/main/assets, src/main/desktop/splashs, src/main/desktop/icons into build dir). 

* **process resources/processIOSResources**

Copy all resources required for iOS (from src/main/resources, src/main/assets, src/main/ios/splashs, src/main/ios/icons into build dir). 

* **process resources/processProdAndroidResources**

Copy all resources required for android production (release) (from src/main/resources, src/main/assets, src/main/android/splashs, src/main/android/icons into build dir). 

* **process resources/processProdDesktopResources**

Copy all resources required for desktop production (release) (from src/main/resources, src/main/assets, src/main/desktop/splashs, src/main/desktop/icons into build dir). 

* **process resources/processProdIOSResources**

Copy all resources required for iOS production (release) (from src/main/resources, src/main/assets, src/main/ios/splashs, src/main/ios/icons into build dir). 

* **scaffold/generateProject**

Generates flash module and all project structure (can only be executed once)

* **scaffold/updateProperties**

Writes all changes in [flair gradle properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties) into corresponding files

* **versioning/incrementVersion**

Increments appVersion in your build.gradle file (to apply version in air app descriptor xmls you need to execute **scaffold/updateProperties** then.
