# Recipes

* Add a new or remove a existing recipe for the cooking iron plate
* output: Resulting item, only supports a stack of one.
* input: Source item, only supports a stack of one.
* cookingTime: Time the item takes to cook in ticks.
* isOvenRecipe: true/false, determine if the plate needs to be set up as an oven

```
mods.amt.Plate.addRecipe(output, input, cookingTime, isOvenRecipe);
mods.amt.Plate.removeRecipe(output);
```

Examples:
```
mods.amt.Plate.addRecipe(<minecraft:stone>, <minecraft:cobblestone>, 100, false);
mods.amt.Plate.removeRecipe(<DCsAppleMilk:defeatedcrow.foodPlate:2>);
```

# Heat sources

* You can register blocks as a heat source
* Action is not undoable, so /mt reload will not remove a scripted heat source and you will get a warning about stuck edits
* block: The block to register. The any metadata specifier is supported.

```
mods.amt.Plate.registerHeatSource(block);
```

Example:
```
mods.amt.Plate.registerHeatSource(<minecraft:sandstone>);
```
