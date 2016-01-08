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

  Contains all resources files that will be loaded into memory at startup, this works the same as [android](http://developer.android.com/guide/topics/resources/providing-resources.html#table1) but actually only support those resource types :
 
  + **drawable** only *.png* and *.jpg* file are suported, no *Nine-Patch* file or *List* file or any other format are suported. To get a drawable from code : 

    ```as3
    getDrawable( "drawable_filename" );
    // or event better using R Class to make sure you don't miss typing filename since you'll get auto completion :
    R.drawable.drawable_filename
    ```
  + **raw** any file, you'll need to know file type to retrieve it, for example : 

    ```as3
    // If your file is a sound
    getSound( "sound_filename" );
    // or event better using R Class to make sure you don't miss typing filename since you'll get auto completion :
    R.sound.sound_filename

    // If your file is a json
    getObject( "json_filename" );
    // or 
    R.object.json_filename

    // For any other file type you'll get a raw file as a ByteArray
    getRaw( "raw_filename" );
    // or 
    R.raw.raw_filename 
    ``` 
  + **values** xml files containing values such as strings, colors, booleans, etc..., for example here is an xml witheach type supported:

    ```xml
    <resources>
      <bool name="bool_id">bool_value(true|false)</bool>
      <color name="color_id">#ffffff</color>
      <dimen name="dimen_id">50dp</dimen>
      <integer name="integer_id">100</integer>
      <string name="string_id">string_text</string>
    </resources>
    ```
  Resource types supported are: 

    - [Boolean](http://developer.android.com/guide/topics/resources/more-resources.html#Bool)
      
      ```as3
      getBool( "boolean_id" );
      // or event better using R Class to make sure you don't miss typing id since you'll get auto completion :
      R.bool.boolean_id
      ```
    - [Color] (http://developer.android.com/guide/topics/resources/more-resources.html#Color) #RRGGBB format only.

      ```as3
      getColor( "color_id" );
      // or
      R.color.color_id
      ```
    - [Dimension] (http://developer.android.com/guide/topics/resources/more-resources.html#Dimension) All units work but *sp*.

      ```as3
      getDimen( "dimen_id" );
      // or
      R.dimen.dimen_id
      ```
    - [Integer] (http://developer.android.com/guide/topics/resources/more-resources.html#Integer)

      ```as3
      getInteger( "integer_id" );
      // or
      R.integer.integer_id
      ```
    - [String] (http://developer.android.com/guide/topics/resources/string-resource.html#String)

      ```as3
      getString( "string_id" );
      // or
      R.string.string_id
      ```

  + **xml** any xml file, to get a xml : 

    ```as3
    getXml( "xml_filename" );
    // or event better using R Class to make sure you don't miss typing filename since you'll get auto completion :
    R.xml.xml_filename
    ```

  Qualifiers suported : 
    + [Language and region](http://developer.android.com/guide/topics/resources/providing-resources.html#LocaleQualifier)
    + [Smallest Width](http://developer.android.com/guide/topics/resources/providing-resources.html#SmallestScreenWidthQualifier)
    + [Screen Density](http://developer.android.com/guide/topics/resources/providing-resources.html#DensityQualifier)
