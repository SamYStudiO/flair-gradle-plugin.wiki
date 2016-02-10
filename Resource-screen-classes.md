Flair library is almost transparent for you but in order to make it works your Starling main class need to inherit from custom class.
If you are already used to [Feathers library](https://github.com/BowlerHatLLC/feathers) you must be used to inherit that Starling main class with either ```Screen```, ```ScrollScreen``` or ```PanelScreen```.
Instead you need to inherit from ```AResourceScreen``` , ```AResourceScrollScreen``` or ```AResourcePanelScreen``` in order to load automatically resources.
These classes inherit from Feathers ones so you may used them the same way.
These class are located under libs_as/flair/controls and belong to flair package.