
## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| player| Players.Player| The Player that is connecting. Messages send here will work unlike with OnPlayerConnectedEarly. May be delayed till after the client is done loading.|

## Example Implementation 

```C#
[ModLoader.ModCallback(ModLoader.EModCallbackType.OnPlayerConnectedLate, "MyMods.ThisMod.OnPlayerConnectedLate")]
public static void OnPlayerConnectedLate(Players.Player player)
{
}
```