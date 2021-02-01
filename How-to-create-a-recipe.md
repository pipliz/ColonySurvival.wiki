To add a recipe by JSON you need to do two things:
1. Create a json file where you will store the recipes. 
2. Modify the modInfo.json **of your mod** to say where the game have to look for the recipes.

### Example of a Recipe by JSON:
```json
[
	{
		"name" : "pipliz.baker.bread",
		"requires" : [
			{"amount":5,"type":"flour"},
			{"type":"firewood"}
		],
		"results" : [
			{"amount":2,"type":"bread"}
		]
	}
]
```
This recipe by JSON is currently [running](https://github.com/pipliz/ColonySurvival/blob/master/gamedata/mods/Pipliz/BaseGame/recipes_baking.json) on Colony Survival


This is the recipe of the bread. A baker use 5 flours and 1 firewood to make 2 breads.

If you want to make that the **recipe is unlocked by a research**, you have to add in the JSON recipe:
```"isOptional" : true```

### Example of adding a json file with recipes to modInfo.json:
```json
[
	{
		"compatibleversions" : [
			"0.6.1"
		],
		"dllpath" : "BaseGame/BaseGame.dll",
		"enabled" : true,
		"jsonFiles" : [
			{
				"fileType" : "addOrReplaceNPCRecipe", 
				"npcType" : "pipliz.baker",
				"relativePath" : "BaseGame/recipes_baking.json"
			}
		],
		"name" : "pipliz.basegame",
		"version" : "0.6.0"
	}
]
```
This modInfo.json is currently [running](https://github.com/pipliz/ColonySurvival/blob/master/gamedata/mods/Pipliz/modInfo.json) on Colony Survival

## Important part of the modInfo.json:
```
"jsonFiles" : [
{
	"fileType" : "addOrReplaceNPCRecipes",  <- Type of JSON you can use "addOrReplacePlayerRecipes" instead
	"npcType" : "pipliz.baker", <- Job which will add the recipe (don't use with "addOrReplacePlayerRecipes")
	"relativePath" : "BaseGame/recipes_baking.json" <- Location of the file with the recipes
}
```

