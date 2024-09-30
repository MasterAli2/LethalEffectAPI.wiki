# Getting Started


## Adding the dependency
First of all you need to add the appropriate BepInDependency attribute to your plugin class.
```cs
[BepInDependency(LethalEffectsAPI.GUID, DependencyFlags.HardDependency)]
public class ExampleMod : BaseUnityPlugin
```

I also recommend to use something like [Lobby Compatibility](https://github.com/MaxWasUnavailable/LobbyCompatibility) to make sure all clients have the mod since if not the effects wont sync across client and it might break functionality of your mod and possibly other mods. 

(I still recommend this no matter what) 


## Creating the effect

You can find the documentation for this section somewhere else as it was too big and had to be moved somewhere else.

