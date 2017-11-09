Add custom block declarations here.

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| items | Dictionary<string, ItemTypesServer.ItemTypeRaw> | A Dictionary object containing the items loaded into the game. |

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.AfterAddingBaseTypes, "MyMods.ThisMod.AfterAddingBaseTypes")]
public static void afterAddingBaseTypes (Dictionary<string, ItemTypesServer.ItemTypeRaw> items)
{

}
```