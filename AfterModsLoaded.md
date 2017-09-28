Called once all mods have been loaded.

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| assemblies | List<ModLoader.ModAssembly> | The assemblies parameter gives you a list of all the mods loaded in the game. |

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.AfterModsLoaded, "pipliz.apiprovider.parsemods")]
public static void AfterModsLoaded (List<ModLoader.ModAssembly> assemblies)
{

}
```