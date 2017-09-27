These are the callbacks for the colony survival mod API.

| Callback Enum | Callback Parameters | Description |
| --- | --- | --- |
| `OnAssemblyLoaded` | (string path) | Called after your mod has been loaded. The path parameter will tell the absulute folder URI your mod is in. |
| `AfterModsLoaded` | (List<ModLoader.ModAssembly> assemblies) | Called once all mods have been loaded. The assemblies parameter gives you a list of all the mods loaded in the game. |
| `OnItemTypeRegistered` |  |  |
| `OnLateUpdate` |  |  |
| `AfterStartup` |  |  |
| `AfterSelectedWorld` |  |  |
| `AfterAddingBaseTypes` |  |  |
| `AfterItemTypesDefined` |  |  |
| `AfterWorldLoad` |  |  |
| `AfterNetworkSetup` |  |  |
| `OnUpdateStart` |  |  |
| `OnUpdate` |  |  |
| `OnUpdateEnd` |  |  |
| `OnGUI` |  |  |
| `OnFixedUpdate` |  |  |
| `OnApplicationFocus` |  |  |
| `OnApplicationPause` |  |  |
| `OnPlayerConnectedEarly` |  |  |
| `OnPlayerDisconnected` |  |  |
| `OnSavingPlayer` |  |  |
| `OnLoadingPlayer` |  |  |
| `OnQuitEarly` |  |  |
| `OnQuit` |  |  |
| `OnQuitLate` |  |  |
| `OnSavedChunkToRegion` |  |  |
| `OnSavedRegionToDisk` |  |  |
| `OnPlayerMoved` |  |  |
| `OnLoadedRegionFromDisk` |  |  |
| `OnLoadedChunkFromRegion` |  |  |
| `OnTryChangeBlockUser` |  |  |
| `OnPlayerConnectedLate` |  |  |
| `OnAddResearchables` |  |  |
| `OnResearchableCompleted` |  |  |
| `OnPlayerDeath` |  |  |
| `OnPlayerRespawn` |  |  |