Called after your mod has been loaded into the game.

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| path | string | The path parameter will tell the absolute folder URI your mod is in with the DLL lodaded. |

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.OnAssemblyLoaded, "Foo.Bar.OnAssemblyLoaded")]
public static void OnAssemblyLoaded(string path)
{
    MOD_FOLDER = Path.GetDirectoryName(path);
}
```