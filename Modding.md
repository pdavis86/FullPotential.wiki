You can create mods for FullPotential using the provided API and Unity's Addressables functionality.

## Make your Assets
There are a variety of interfaces provided by the API for creating custom assets in FullPotential. For example, you can add a custom accessory by creating a class that inherits from FullPotential.Api.Registry.Crafting.IGearAccessory and implementing all required members.

Localisation files must be a JSON file Addressable with the path "{modPrefix}/Localization/{culture-name}.json" e.g. "MyMod/Localization/en-GB.json"

## Ready your Mod for use
* Create a class called "Registration" that inherits from UnityEngine.MonoBehaviour and FullPotential.Api.Modding.IMod
* Implement GetRegisterableTypes() to return an array of types that you have defined in your mod (defined further down)
* TBC - Implement GetNetworkPrefabs() to return prefabs that will need to be registered with the multiplayer engine
* In unity, make this MonoBehaviour Addressable with the path "{modPrefix}/Registration"