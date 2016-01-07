* **atlases/generateAtlases**

This task publishes all your [TexturePacker](https://www.codeandweb.com/texturepacker) atlases (.tps) found in your src/main directory. If you set **generateATFTexturesFromAtlases** to true from your [flair gradle properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties), this will also generates atf textures from those atlases.

* **generated/generateFontClass**

This task generates Fonts class in src/main/generated. Font class embeds all fonts found in src/main/fonts directory. You need to add "Bold/Italic/Cff" explicitly in your font file name (for example arialBold.ttf, arialBoldItalicCff.ttf, verdanaCff.ttf), for better readability and class property name generation use camelCase with your font file names.

* **generated/autoGenerateFontClass**

Same as previous task but will also run a daemon to listen for changes in src/main/fonts directory to automaticaly generate Font class

* **generated/generateResourceClass**

This task generates R class in src/main/generated. R class works the same way android R class but will give you a typed reference to all resources instead of an id.

* **generated/autoGenerateResourceClass**

Same as previous task but will also run a daemon to listen for changes in src/main/resources directory to automaticaly generate R class

* **process resources/processAndroidResources**

* **process resources/processDesktopResources**

* **process resources/processIOSResources**

* **process resources/processProdAndroidResources**

* **process resources/processProdDesktopResources**

* **process resources/processProdIOSResources**

* **scaffold/generateProject**

* **scaffold/updateProperties**

* **versioning/incrementVersion**

