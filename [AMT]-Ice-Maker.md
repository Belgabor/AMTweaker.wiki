# Recipes

* Add a new or remove a existing recipe for the ice maker
* output: Resulting item.
* input: Source item, only supports a stack of one.
* container (optional): Secondary output, mostly intended to be an empty container resulting from the input.

```
mods.amt.IceMaker.addRecipe(output, input);
mods.amt.IceMaker.addRecipe(output, input, container);
mods.amt.IceMaker.removeRecipe(output);
```

Examples:
```
mods.amt.IceMaker.addRecipe(<minecraft:packed_ice>*4, <minecraft:ice>);
mods.amt.IceMaker.removeRecipe(<DCsAppleMilk:defeatedcrow.iceCreamBlock>);
```

# Charge Items

* You can register items to provide cooling "charge" for the ice maker
* item: The item to provide the charge, only supports a stack of one.
* charge: The amount of charge the item provides (for reference: by default ice is 8)
* Note: currently vanilla ice and snow blocks are hardcoded and cannot be removed.

```
mods.amt.IceMaker.registerChargeItem(item, charge);
mods.amt.IceMaker.unregisterChargeItem(item);
```

Example:
```
mods.amt.IceMaker.registerChargeItem(<minecraft:packed_ice>, 32);
mods.amt.IceMaker.unregisterChargeItem(<DCsAppleMilk:defeatedcrow.icyCrystal>);
```
