Register Jobs and Recipes here.

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| none | | |

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.AfterItemTypesDefined, "MyMods.ThisMod.AfterItemTypesDefined")]
[ModLoader.ModCallbackProvidesFor("pipliz.apiprovider.jobs.resolvetypes")]
public static void AfterItemTypesDefined()
{

}
```