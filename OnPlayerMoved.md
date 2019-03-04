
## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
|player|Players.Player |The player that moved.|

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.OnPlayerMoved, "MyMod.ThisMod.OnPlayerMoved")]
public static void OnPlayerMoved(Players.Player player)
{

}
```