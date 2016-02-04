Flair comes up with a light template so you can already compile and test your project when set up.

![template](images/template.png)

This template is a great way to start working if you don't want to bother with some common initializations. Here is a listing of what template do for you:

* Initialize native Stage (src/main/actionscript/{packageName}/AMain.as)
* Initialize Starling (src/main/actionscript/{packageName}/AMain.as)
* Initialize Gestouch (src/main/actionscript/{packageName}/AMain.as)
* Stop/resume Starling on deactivate/activate (src/main/actionscript/{packageName}/AMain.as)
* Manage splash screens (src/main/actionscript/{packageName}/AMain.as)
* Manage device orientation (src/main/actionscript/{packageName}/AMain.as)
* Create a main class for each platform you want to target (these class can be retrieve under each platform folder > src/{platform}/actionscript/{packageName}/Main{platform}.as)
* Create a Starling main class (src/main/actionscript/{packageName}/view/StarlingMain.as)
* Create 2 demo screens (src/main/actionscript/{packageName}/view/home/HomeScreen.as and otherScreen/OtherScreen.as)

You may delete theses files if you want to start on your own but keep in mind if you want to use [Flair resource management](Resource-management-overview) your **Starling main class should inherit from AResourceScreen, AResourceScrollScreen or AResourcePanelScreen**. 


