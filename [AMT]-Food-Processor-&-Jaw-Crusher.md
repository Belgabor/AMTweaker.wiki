# Recipes

* Add a new or remove a existing recipe for the food processor or jaw crusher
* Remove accepts wildcards, see example (`v0.31a`)
* output: Resulting item.
* secondary: Optional secondary item.
* inputs: List of source items, up to 9. Each must be a stack of one. The items support both oredictionary entries and the any metadata/damage specifier.
* isFoodRecipe: Determines if the recipe is for the food processor (true) or the jaw crusher (false)
* secondaryChance (optional): float, 0-1. Determines the chance of secondary output. Defaults to 1.
* forceReturnContainer (optional, `v0.3a`): enforces return of a containing item (not entirely sure what it does)
* tier (optional, `v1.0`, Jaw Crusher only): recipe tier.

```
mods.amt.Processor.addRecipe(output, secondary, inputs, isFoodRecipe);
mods.amt.Processor.addRecipe(output, secondary, inputs, isFoodRecipe, secondaryChance);
mods.amt.Processor.addRecipe(output, secondary, inputs, isFoodRecipe, secondaryChance, forceReturnContainer);
mods.amt.Processor.addRecipe(output, secondary, inputs, isFoodRecipe, secondaryChance, forceReturnContainer, tier);
mods.amt.Processor.removeRecipe(output);
```

Examples:
```
mods.amt.Processor.addRecipe(<minecraft:cobblestone>*5, <minecraft:sand>*5, [<minecraft:stone>], false, 0.5);
mods.amt.Processor.removeRecipe(<DCsAppleMilk:defeatedcrow.mincedFoods:8>);
mods.amt.Processor.removeRecipe(<DCsAppleMilk:defeatedcrow.oreDust:*>);
```

If you need tiered recipes, you can use this alternate syntax (`v1.0`). This automatically makes it a Jaw Crusher recipe.

```
mods.amt.Processor.addRecipeTier(output, inputs, tier);
mods.amt.Processor.addRecipeTier(output, secondary, inputs, tier);
mods.amt.Processor.addRecipeTier(output, secondary, inputs, tier, secondaryChance);
mods.amt.Processor.addRecipeTier(output, secondary, inputs, tier, secondaryChance, forceReturnContainer);
```
