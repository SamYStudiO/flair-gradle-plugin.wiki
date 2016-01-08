![scaffold](scaffold.png)

* **libs_ane**

Contains all air native extension, flair comes out with [flair.PhysicalDensity.ane](https://github.com/SamYStudiO/flair-physical-density-ane).

* **libs_as**

Contains all non compiled (as files) external libraries, flair comes out with [Starling](https://github.com/Gamua/Starling-Framework), [Feathers](https://github.com/BowlerHatLLC/feathers), [as3-signals](https://github.com/robertpenner/as3-signals), [gestouch](https://github.com/fljot/Gestouch) and [Flair](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Actionscript-Libary) libraries.

* **libs_swc**

Contains all compiled libraries, flair comes out with [flair-Logger.swc](https://github.com/SamYStudiO/flair-logger).

* **src/main/actionscript**

Contains your projects classes, you can learn more about classes included at startup in [xxx]() page.

* **src/main/android**, **src/main/desktop**, **src/main/ios**

Contains all platform specefic files, this includes certificates, icons, splashscreens and app descriptor xml.

* **src/main/assets**

Contains any files that will be packaged into application but you'll need to load manually at runtime. Any files in this directory wil not be load into memory at startup in contrary to files in resources directory

* **src/main/fonts**

Contains all font files

* **src/main/generated**

Contains Fonts and R class, theses classes may be auto generated from src/main/fonts and src/main/resources directories using corresponding [flair gradle tasks](https://github.com/SamYStudiO/flair-gradle-plugin/wiki/Flair-Gradle-Tasks).

* **src/main/resources**

Contains all resources files that will be loaded into memory at startup, this works the same as [android](http://developer.android.com/guide/topics/resources/providing-resources.html) but actually only support those resource types : 
  * drawable
  * raw
  * values
  * xml

Qualifiers suported : 
  * [Language and region](http://developer.android.com/guide/topics/resources/providing-resources.html#LocaleQualifier)
  * [smallestWidth](http://developer.android.com/guide/topics/resources/providing-resources.html#SmallestScreenWidthQualifier)
  * [Screen density](http://developer.android.com/guide/topics/resources/providing-resources.html#DensityQualifier)

[Values](http://developer.android.com/guide/topics/resources/more-resources.html) supported : 
  * [Boolean](http://developer.android.com/guide/topics/resources/more-resources.html#Bool)
  * [Color] (http://developer.android.com/guide/topics/resources/more-resources.html#Color) #RRGGBB format only
  * [Dimension] (http://developer.android.com/guide/topics/resources/more-resources.html#Dimension) All units work but *sp*
  * [Integer] (http://developer.android.com/guide/topics/resources/more-resources.html#Integer)
  * [String] (http://developer.android.com/guide/topics/resources/string-resource.html#String)