* **atlases/generateAtlases**

This task publishes all your [TexturePacker](https://www.codeandweb.com/texturepacker) atlases (.tps) found in your src/main directory. If you set generateATFTexturesFromAtlases to true from your [flair gradle properties](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Properties), this will also generates atf textures from thoses atlases.

* **generated/generateFontClass**

This task generates Fonts class in src/main/generated. Font class embeds all fonts found in src/main/fonts directory. You need to add "Bold/Italic/Cff" explicitly in your font file name (for example arialBold.ttf, arialBoldItalicCff.ttf, verdanaCff.ttf), for better readability and class property name generation use camelCase with your font file names.

* **generated/autoGenerateFontClass**

* **generated/generateResourceClass**

* **generated/autoGenerateResourceClass**

* **process resources/processAndroidResources**

* **process resources/processDesktopResources**

* **process resources/processIOSResources**

* **process resources/processProdAndroidResources**

* **process resources/processProdDesktopResources**

* **process resources/processProdIOSResources**

* **scaffold/generateProject**

* **scaffold/updateProperties**

* **versioning/incrementVersion**

