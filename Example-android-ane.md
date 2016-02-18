Its actually pretty common to have some native extensions for specific platform (iOS, Android and Desktop).
Here is an example to add specific extensions from Android, edit your build.gradle file with the following:
```
flair {
  packageName "com.hello.world"

  ...

  ios {
    ...
  }

  android {
    ...
  }
}

dependencies {
  androidNativeLibrary fileTree( dir: "app/libs_ane_android" , include: "*.ane" )
}
```
Create then *libs_ane_android* folder under *app* folder and add you Android native extensions, these extensions will be packaged with Android only.