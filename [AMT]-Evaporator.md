# Recipes

* Add a new or remove a existing recipe for the evaporator
* **Note:** Removal uses the input item, this is not a typo.
* output: Resulting item.
* secondary: Fluid output, remember to set stack size (in mB).
* input: Source item.
* returnContainer (optional): true/false. Determines whether the recipe should return a container if applicable. Defaults to true.

```
mods.amt.Evaporator.addRecipe(output, secondary, input);
mods.amt.Evaporator.addRecipe(output, secondary, input, returnContainer);
mods.amt.Evaporator.removeRecipe(input);
```

Examples:
```
mods.amt.Evaporator.addRecipe(<minecraft:sand>, <liquid:water> * 1000, <minecraft:clay>);
mods.amt.Evaporator.removeRecipe(<minecraft:double_plant:4>);
```
